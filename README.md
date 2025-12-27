# Compliant AI Assistant

AI assistant with guardrails, PII protection, and full audit trail. A learning project demonstrating AI governance patterns.

## Overview

**Difficulty**: Medium-Hard | **Time**: 5-6 weeks | **Primary Learning**: AI governance & guardrails

This project builds an AI assistant for client communications with comprehensive compliance controls: input guardrails, output validation, PII protection, and full audit logging. Essential for regulated industries.

### What You'll Learn
- Guardrails implementation (NeMo/Guardrails AI)
- Audit logging architecture
- PII detection and handling
- Compliance reporting and dashboards

### Why This Matters
Regulated industries need demonstrable AI governance. Being able to build compliant AI systems is a leadership requirement.

---

## Tech Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| LLM | Claude 3.5 Sonnet | Generation |
| Guardrails | Guardrails AI / NeMo | Input/output validation |
| PII Detection | Microsoft Presidio | Privacy protection |
| Audit Log | PostgreSQL | Compliance trail |
| Observability | Langfuse | Tracing |
| API | FastAPI | Interface |

---

## Architecture

```
User Input
     │
     ▼
┌─────────────────────────────────────────────────────────┐
│                   INPUT GUARDRAILS                       │
├─────────────────────────────────────────────────────────┤
│  □ Prompt injection detection                           │
│  □ Topic restriction (off-topic blocking)               │
│  □ Jailbreak attempt detection                          │
│  □ Rate limiting                                        │
└────────────────────────┬────────────────────────────────┘
                         │ PASS
                         ▼
┌─────────────────────────────────────────────────────────┐
│                   PII DETECTION                          │
├─────────────────────────────────────────────────────────┤
│  □ Detect: SSN, Credit Card, Phone, Email, Names        │
│  □ Action: Mask, Redact, or Block                       │
│  □ Log: PII detection events                            │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│                   LLM GENERATION                         │
├─────────────────────────────────────────────────────────┤
│  Claude 3.5 Sonnet                                       │
│  - System prompt with compliance instructions           │
│  - Required disclaimers                                  │
│  - Tone/style guidelines                                │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│                  OUTPUT VALIDATION                       │
├─────────────────────────────────────────────────────────┤
│  □ Required disclaimers present                         │
│  □ Banned phrases absent                                │
│  □ Factual claims grounded                              │
│  □ PII not leaked in output                             │
│  □ Tone appropriate                                     │
└────────────────────────┬────────────────────────────────┘
                         │ PASS
                         ▼
┌─────────────────────────────────────────────────────────┐
│                    AUDIT LOGGING                         │
├─────────────────────────────────────────────────────────┤
│  Every interaction logged:                               │
│  - Timestamp, user_id, session_id                       │
│  - Input (sanitized)                                    │
│  - Output                                               │
│  - Guardrail triggers                                   │
│  - PII detections                                       │
│  - Validation results                                   │
└─────────────────────────────────────────────────────────┘
                         │
                         ▼
                   Response to User
```

---

## Guardrails Configuration

### Input Guardrails

| Guardrail | Description | Action |
|-----------|-------------|--------|
| **Prompt Injection** | Detect attempts to override system prompt | Block + Alert |
| **Topic Restriction** | Block off-topic requests (e.g., coding help) | Block + Log |
| **Jailbreak Detection** | Detect manipulation attempts | Block + Alert |
| **Rate Limiting** | Prevent abuse | Throttle |
| **Language Check** | Ensure appropriate language | Block |

### Output Guardrails

| Guardrail | Description | Action |
|-----------|-------------|--------|
| **Disclaimer Check** | Required disclaimers present | Retry or Append |
| **Banned Phrases** | No prohibited content | Retry |
| **PII Leakage** | No PII in output | Redact |
| **Factuality** | Claims must be grounded | Flag for review |
| **Tone Check** | Professional tone | Retry |

---

## Implementation Plan

### Phase 1: Foundation (Week 1-2)

#### Week 1: Basic Assistant
- [ ] Set up project structure
- [ ] Implement basic LLM assistant
- [ ] Add Langfuse tracing
- [ ] Create API endpoints
- [ ] Test basic flow

#### Week 2: Audit Logging
- [ ] Design audit schema
- [ ] Implement PostgreSQL logger
- [ ] Log all interactions
- [ ] Create basic query interface
- [ ] Test logging completeness

### Phase 2: Guardrails (Week 3-4)

#### Week 3: Input Guardrails
- [ ] Integrate Guardrails AI
- [ ] Implement prompt injection detection
- [ ] Add topic restrictions
- [ ] Build jailbreak detection
- [ ] Test with adversarial inputs

#### Week 4: Output Guardrails
- [ ] Implement disclaimer checker
- [ ] Add banned phrase detection
- [ ] Build tone validator
- [ ] Create retry/fix logic
- [ ] Test output quality

### Phase 3: PII & Compliance (Week 5)

#### Week 5: PII Protection
- [ ] Integrate Microsoft Presidio
- [ ] Configure entity recognition
- [ ] Implement masking/redaction
- [ ] Add PII logging
- [ ] Test with sample PII data

### Phase 4: Dashboard & Polish (Week 6)

#### Week 6: Compliance Dashboard
- [ ] Build compliance metrics dashboard
- [ ] Add guardrail trigger visualization
- [ ] Create PII detection reports
- [ ] Generate audit reports
- [ ] Documentation

---

## Key Files Structure

```
compliant-ai-assistant/
├── src/
│   ├── assistant/
│   │   ├── core.py              # Main assistant
│   │   └── prompts.py           # System prompts
│   ├── guardrails/
│   │   ├── input.py             # Input validation
│   │   ├── output.py            # Output validation
│   │   └── config.py            # Guardrail rules
│   ├── pii/
│   │   ├── detector.py          # PII detection
│   │   └── handlers.py          # Mask/redact logic
│   ├── audit/
│   │   ├── logger.py            # Audit logging
│   │   ├── models.py            # Log schemas
│   │   └── reports.py           # Report generation
│   └── api/
│       └── routes.py            # FastAPI routes
├── tests/
│   ├── test_guardrails/
│   ├── test_pii/
│   └── test_audit/
└── dashboard/
    └── compliance.py            # Streamlit dashboard
```

---

## Sample Code

### Guardrails Integration
```python
from guardrails import Guard
from guardrails.hub import DetectPII, ToxicLanguage

guard = Guard().use_many(
    DetectPII(pii_entities=["SSN", "CREDIT_CARD", "PHONE"]),
    ToxicLanguage(threshold=0.8),
)

@observe(name="generate_response")
async def generate_response(user_input: str, context: dict) -> dict:
    # Input validation
    input_result = guard.validate(user_input)
    if not input_result.validation_passed:
        await log_guardrail_trigger("input", input_result.failed_validations)
        return {"error": "Input validation failed", "details": input_result.errors}

    # Generate response
    response = await llm.generate(user_input, context)

    # Output validation
    output_result = guard.validate(response.text)
    if not output_result.validation_passed:
        await log_guardrail_trigger("output", output_result.failed_validations)
        response = await retry_with_fixes(user_input, context, output_result)

    # Audit log
    await audit_log.record(
        user_id=context["user_id"],
        input=user_input,
        output=response.text,
        guardrail_events=input_result.events + output_result.events
    )

    return {"response": response.text}
```

### PII Detection
```python
from presidio_analyzer import AnalyzerEngine
from presidio_anonymizer import AnonymizerEngine

analyzer = AnalyzerEngine()
anonymizer = AnonymizerEngine()

def detect_and_mask_pii(text: str) -> tuple[str, list]:
    """Detect PII and return masked text with detection log."""
    results = analyzer.analyze(text=text, language="en")

    if results:
        masked = anonymizer.anonymize(text=text, analyzer_results=results)
        detections = [{"type": r.entity_type, "score": r.score} for r in results]
        return masked.text, detections

    return text, []
```

### Audit Logging
```python
from sqlalchemy import Column, String, DateTime, JSON
from sqlalchemy.orm import declarative_base

Base = declarative_base()

class AuditLog(Base):
    __tablename__ = "audit_logs"

    id = Column(String, primary_key=True)
    timestamp = Column(DateTime)
    user_id = Column(String)
    session_id = Column(String)
    input_text = Column(String)  # Sanitized
    output_text = Column(String)
    guardrail_triggers = Column(JSON)
    pii_detections = Column(JSON)
    validation_results = Column(JSON)
    latency_ms = Column(Integer)
    token_count = Column(Integer)
    cost_usd = Column(Float)

async def log_interaction(data: dict):
    """Log every interaction for compliance."""
    log = AuditLog(
        id=str(uuid4()),
        timestamp=datetime.utcnow(),
        **data
    )
    await session.add(log)
    await session.commit()
```

---

## Success Criteria

### Functional
- [ ] All guardrails trigger correctly on test cases
- [ ] PII detection catches 95%+ of test PII
- [ ] Audit log captures every interaction
- [ ] Dashboard shows compliance metrics

### Compliance
- [ ] Required disclaimers in 100% of outputs
- [ ] Zero PII leakage in outputs
- [ ] Full audit trail available
- [ ] Guardrail triggers logged

### Performance
- [ ] Latency overhead < 500ms
- [ ] Dashboard loads in < 3 seconds
- [ ] Audit queries complete in < 1 second

---

## Compliance Dashboard Metrics

| Metric | Description |
|--------|-------------|
| **Guardrail Trigger Rate** | % of requests triggering guardrails |
| **PII Detection Rate** | % of requests with PII detected |
| **Disclaimer Compliance** | % of outputs with required disclaimers |
| **Block Rate** | % of requests blocked |
| **Average Latency** | Response time with guardrails |
| **Cost per Request** | Token cost tracking |

---

## Fitness Variant: Health Advice Assistant

Same patterns apply to **Health/Fitness Advice**:

| Finance Guardrail | Health Equivalent |
|-------------------|-------------------|
| Investment disclaimer | Medical disclaimer |
| Banned financial advice | Banned medical diagnoses |
| Regulatory compliance | HIPAA compliance |
| PII (SSN, accounts) | PHI (health records) |

---

## Resources

- [Guardrails AI Documentation](https://docs.guardrailsai.com/)
- [NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails)
- [Microsoft Presidio](https://microsoft.github.io/presidio/)
- [AI Governance Best Practices](https://www.anthropic.com/research/core-views-on-ai-safety)

## License

MIT License
