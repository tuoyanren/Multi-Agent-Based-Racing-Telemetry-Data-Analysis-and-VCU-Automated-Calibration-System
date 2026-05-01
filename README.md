# Embedded Debug Agent

**Multi-Agent Diagnostic System for ARM Cortex-M / STM32 Embedded Debugging**

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

---

## The Problem

Embedded firmware debugging is **brutally slow**. When your STM32 hits a HardFault, you face:

- A hex dump of registers (CFSR, HFSR, BFAR, PC, LR...)
- A 1,500-page Reference Manual to decode what each bit means
- Hundreds of HAL library source files to trace
- Forum posts from 2014 that may or may not apply to your chip

Going from "HardFault at 0x0800456C" to "I forgot `__HAL_RCC_GPIOB_CLK_ENABLE()`" routinely takes **2 hours to 2 days** — especially for developers new to Cortex-M exception handling.

**Embedded Debug Agent** shortens this to **under a minute** using a LangGraph-based multi-agent pipeline with chain-of-thought reasoning.

---

## How It Works

The system uses **4 specialized AI agents** arranged in a pipeline, orchestrated by LangGraph:

```
                          ┌──────────────────┐
                          │   Raw Debug Dump  │
                          │  (serial output,  │
                          │  register values, │
                          │   stack trace)    │
                          └────────┬─────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │  AGENT 1: LOG PARSER         │
                    │  • Extracts exception type   │
                    │  • Parses register values    │
                    │  • Structures stack trace    │
                    │  • Produces structured JSON  │
                    └──────────────┬──────────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │  AGENT 2: KNOWLEDGE RETRIEVER│
                    │  • ARM Cortex-M TRM lookup   │
                    │  • CFSR/HFSR bit decoding    │
                    │  • STM32 HAL bug patterns    │
                    │  • Matches known signatures  │
                    └──────────────┬──────────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │  AGENT 3: DIAGNOSTIC REASONER│
                    │  • Chain-of-Thought trace    │
                    │  • Observe → Hypothesize →  │
                    │    Evaluate → Prune → Conclude│
                    │  • Confidence scoring        │
                    │  • Generates fix code        │
                    └──────────────┬──────────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │  AGENT 4: VERIFIER           │
                    │  • Checks consistency with   │
                    │    original evidence         │
                    │  • Verdict: CONFIRMED /      │
                    │    LIKELY / NEEDS_MORE_DATA  │
                    │  • Produces testing checklist│
                    └──────────────┬──────────────┘
                                   │
                          ┌────────▼─────────┐
                          │  Diagnostic Report │
                          │  • Root cause      │
                          │  • Fix code (C)    │
                          │  • Reasoning trace │
                          │  • Test checklist  │
                          └────────────────────┘
```

### Agent Details

| Agent | Role | Key Capability |
|-------|------|---------------|
| **Log Parser** | Structure raw dumps | Regex fallback + Claude-enhanced extraction |
| **Knowledge Retriever** | Find relevant references | Embedded ARM/STM32 knowledge base + RAG patterns |
| **Diagnostic Reasoner** | Root cause analysis | Chain-of-thought: Observe → Hypothesize → Evaluate → Prune → Conclude |
| **Verifier** | Validate conclusions | Evidence consistency check + testing checklist generation |

### Two Operating Modes

- **With Anthropic API key**: Full Claude-powered chain-of-thought reasoning with multi-hypothesis generation and nuanced confidence scoring
- **Without API key**: Local heuristic engine with rule-based CFSR/HFSR decoding, bug pattern matching, and structured diagnostic chains — fully functional offline

---

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/embedded-debug-agent.git
cd embedded-debug-agent
pip install -r requirements.txt
```

For Claude-powered reasoning (optional but recommended):
```bash
export ANTHROPIC_API_KEY="sk-ant-..."
```

---

## Usage

### CLI

```bash
# Diagnose a captured debug dump
python run.py examples/hardfault_imprecise.txt

# Pipe from serial monitor
cat /tmp/stm32_crash.log | python run.py -

# JSON output for integration with CI/CD
python run.py examples/busfault_precise.txt --json

# List all built-in examples
python run.py --list-examples
```

### Python API

```python
from src.orchestrator import diagnose

raw_dump = open("my_crash.log").read()
result = diagnose(raw_dump)

print(result["final_report"])
# Access structured data:
parsed = result["parsed_log"]
hypotheses = result["diagnostic_hypotheses"]
```

---

## Example: IMPRECISERR Diagnosis

**Input** — Raw HardFault dump from STM32F407:
```
HFSR = 0x40000000   (FORCED)
CFSR = 0x00000400   (IMPRECISERR)
PC  = 0x0800456C    (inside HAL_UART_Transmit)
```

**Output** — The system produces:

```
══════════════════════════════════════════════════════════
  EMBEDDED DEBUG DIAGNOSTIC REPORT
══════════════════════════════════════════════════════════

## Exception: HardFault / IMPRECISERR

### Register Snapshot
     PC = 0x0800456C
     LR = 0x08002345
   CFSR = 0x00000400
   HFSR = 0x40000000

## Most Likely Root Cause (confidence: 85%)

A peripheral clock was not enabled before register access. The write
was buffered and the actual bus fault occurred asynchronously. Most
common cause: missing __HAL_RCC_UART4_CLK_ENABLE() before calling
HAL_UART_Transmit.

### Diagnostic Reasoning Chain
[OBSERVE] CFSR bit 10 set → IMPRECISERR — deferred/async bus error
[OBSERVE] HFSR FORCED=1 → BusFault escalated because handler not enabled
[OBSERVE] PC inside HAL_UART_Transmit at offset +108
[HYPOTHESIZE] H1: UART4 clock not enabled before HAL_UART_Transmit call
[HYPOTHESIZE] H2: DMA writing to disabled peripheral
[HYPOTHESIZE] H3: Stack overflow → random memory access → deferred error
[EVALUATE] H1 is the #1 pattern for IMPRECISERR on STM32
[EVALUATE] LR=0x08002345 shows caller is sensor_task — check for
           __HAL_RCC_UART4_CLK_ENABLE in sensor_task init
[EVIDENCE] RCC->AHB1ENR does NOT show UART4 clock enabled
[PRUNE] H2 unlikely — no DMA configured in this code section
[PRUNE] H3 inconsistent — stack high water mark is adequate

### Recommended Fix
__HAL_RCC_UART4_CLK_ENABLE();  // Add BEFORE HAL_UART_Transmit

### Verification
Verdict: CONFIRMED (confidence: 85%)
```

---

## Built-in Knowledge Base

The system embeds a comprehensive ARM Cortex-M knowledge base covering:

| Category | Contents |
|----------|----------|
| **ARM Exceptions** | All CFSR/UFSR/BFSR/MMFSR bit definitions, HFSR flags |
| **Fault Types** | IACCVIOL, DACCVIOL, IBUSERR, PRECISERR, IMPRECISERR, UNDEFINSTR, INVSTATE, INVPC, NOCP, UNALIGNED, DIVBYZERO |
| **STM32 Bug Patterns** | 8 documented common bug patterns with exception signatures, code smells, and fix templates |
| **Clock Checklist** | GPIO, USART, SPI, I2C, TIM, DMA, ADC, SDMMC peripheral clock requirements |
| **HardFault Handler** | Ready-to-use HardFault_Handler skeleton in C with stacked register capture |

---

## Project Structure

```
embedded-debug-agent/
├── run.py                         # Entry point
├── requirements.txt
├── src/
│   ├── orchestrator.py            # LangGraph multi-agent workflow
│   ├── state.py                   # Shared state definitions (TypedDict)
│   ├── cli.py                     # Rich CLI interface
│   ├── agents/
│   │   ├── log_parser.py          # Agent 1: Raw dump → structured JSON
│   │   ├── knowledge_retriever.py # Agent 2: Knowledge base lookup
│   │   ├── diagnostic_reasoner.py # Agent 3: Chain-of-thought reasoning
│   │   └── verifier.py            # Agent 4: Evidence verification
│   ├── knowledge/
│   │   ├── arm_exceptions.py      # ARM Cortex-M fault encyclopedia
│   │   └── stm32_patterns.py      # Common STM32 HAL bug patterns
│   └── prompts/
│       └── __init__.py            # System prompts for each agent
├── examples/
│   ├── hardfault_imprecise.txt    # Sample: IMPRECISERR (clock missing)
│   ├── hardfault_undefined_instruction.txt  # Sample: Stack overflow
│   └── busfault_precise.txt       # Sample: PRECISERR (GPIOB clock)
└── tests/
    └── test_agents.py             # Unit tests for all agents
```

---

## Technical Details

### Chain-of-Thought Reasoning

The Diagnostic Reasoner follows a structured reasoning protocol:

1. **Observe** — Extract facts from registers (CFSR bits, PC location, HFSR flags)
2. **Hypothesize** — Generate 2-3 plausible root causes ranked by prior probability
3. **Evaluate** — Test each hypothesis against ALL available evidence
4. **Prune** — Eliminate hypotheses that conflict with any evidence
5. **Conclude** — State the most likely root cause with confidence score (0.0-1.0)

### Offline Fallback

When no API key is configured, the system uses a deterministic rule engine:
- Regex-based register extraction
- CFSR/HFSR bit mask decoding
- Pattern matching against the 8 known STM32 bug signatures
- Heuristic chain-of-thought generation
- All functionality preserved — only the nuanced multi-hypothesis reasoning is API-dependent

---

## Contributing

Contributions welcome! Areas that would benefit from community input:

- Bug patterns for other MCU families (STM32G0, STM32H5, nRF52, ESP32, etc.)
- Additional example dumps with real crash logs
- CI/CD integration examples (GitHub Actions, GitLab CI)
- Desktop GUI frontend

---

## License

MIT — see [LICENSE](LICENSE) file.

---

*Built with LangGraph + Anthropic Claude. Developed for the embedded systems community.*
