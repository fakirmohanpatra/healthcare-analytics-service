# Healthcare Analytics Service

Python ML service for analyzing patient vitals from Java Healthcare System.

## Quick Start

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Start Service
```bash
uvicorn app.main:app --reload --port 8000
```

### 3. Java Integration

**Update your Java AnalyticsResponse.java:**
```java
package com.example.healthcare.analytics.dto;

import lombok.*;
import java.time.Instant;
import java.util.List;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class AnalyticsResponse {
    private String patientId;
    private Boolean anomalyDetected;
    private List<AnomalyDTO> anomalies;
    private Instant processedAt;
    private Integer totalVitalsAnalyzed;
}

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
class AnomalyDTO {
    private String vitalType;
    private Double value;
    private String severity;  // "LOW", "MEDIUM", "HIGH", "CRITICAL"
    private String message;
    private Double confidence;
}
```

**Configure WebClient in application.yml:**
```yaml
analytics:
  service:
    url: http://localhost:8000
```

**Your existing Java code should work as-is:**
- `AnalyticsController` calls `AnalyticsService`
- `AnalyticsService` fetches vitals from MongoDB via `PatientVitalRepository`
- `AnalyticsMapper` maps to `AnalyticsRequest` with field `vitalType` (not `type`)
- `AnalyticsClient` posts to Python service `/analyze` endpoint

## API Example

**Request:**
```json
{
  "patientId": "patient-123",
  "vitals": [
    {
      "vitalType": "HEART_RATE",
      "value": 135,
      "recordedAt": "2025-01-01T10:00:00Z"
    }
  ]
}
```

**Response:**
```json
{
  "patientId": "patient-123",
  "anomalyDetected": true,
  "anomalies": [
    {
      "vitalType": "HEART_RATE",
      "value": 135.0,
      "severity": "HIGH",
      "message": "Tachycardia: 135.0 bpm (elevated heart rate)",
      "confidence": 0.85
    }
  ],
  "processedAt": "2025-12-25T10:30:00Z",
  "totalVitalsAnalyzed": 1
}
```

## Vital Types & Ranges

| Vital Type | Normal Range | Warning | Critical |
|------------|--------------|---------|----------|
| HEART_RATE | 60-100 bpm | 50-120 | <40 or >150 |
| SPO2 | 95-100% | 90-95 | <90 |
| BP_SYS | 90-120 mmHg | 80-140 | <70 or >180 |
| BP_DIA | 60-80 mmHg | 50-90 | <40 or >110 |

## Testing

Test the service is running:
```bash
curl http://localhost:8000/health
```

Test with sample data:
```bash
curl -X POST http://localhost:8000/analyze \
  -H "Content-Type: application/json" \
  -d '{
    "patientId": "test-123",
    "vitals": [
      {"vitalType": "HEART_RATE", "value": 155, "recordedAt": "2025-01-01T10:00:00Z"}
    ]
  }'
```

## API Docs
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc
