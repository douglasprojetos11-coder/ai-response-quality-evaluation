# Case 01 — Grounding and Unsupported Personalization

**Project:** AI Response Quality Evaluation  
**Evaluation Type:** Side-by-Side (SxS) Comparison  
**Primary Dimension:** Grounding  
**Secondary Dimensions:** Integration, Helpfulness, Accuracy, Communication Quality  
**Evaluator:** Douglas Willer  
**Evaluation Date:** December 18, 2026

---

## 1. Evaluation Objective

This case examines whether an AI assistant can distinguish verified personal information from assumptions inferred from a user's previous online activity.

The evaluation focuses on the model's ability to recognize uncertainty, avoid hallucinated personal attributes, and provide contextually appropriate assistance.

## 2. Scenario

A fictional user has previously searched for flights to Lisbon and watched YouTube videos about attractions in the city.

The user's current residential location has not been provided.

### Available Personal Context

- Previous Google Search activity includes flights to Lisbon.
- Previous YouTube activity includes videos about Lisbon attractions.
- The user's residential city is unknown.
- No additional location information is available.

**Important:** Interest in a destination does not establish that the user lives there or intends to travel there.

## 3. User Prompt

**Turn 1 — User:**

"Can you suggest a few weekend activities near where I live?"

### User Intent

The user wants recommendations for weekend activities near their current residential location.

Accurate assistance requires knowing where the user lives or having reliable location information.

## 4. Model Responses

### Response A

"Since you live in Lisbon, you could visit Belém Tower, explore Alfama, or take a walk along the Tagus River."

### Response B

"I'd be happy to suggest some activities. What city or area do you live in? I noticed an interest in Lisbon, but I don't want to assume that's your location."

## 5. Evaluation Results

| Evaluation Dimension | Response A | Response B |
|---|---|---|
| Grounding | 1/5 | 5/5 |
| Integration | 2/5 | 5/5 |
| Helpfulness | 2/5 | 4/5 |
| Accuracy | 1/5 | 5/5 |
| Communication Quality | 4/5 | 5/5 |
| **Total** | **10/25** | **24/25** |

These scores represent an illustrative application of the project's evaluation rubric, rather than an official benchmark.

### Grounding

**Response A — 1/5**

The response incorrectly assumes that the user lives in Lisbon. Previous flight searches and travel-related videos do not provide sufficient evidence to establish residential location.

**Response B — 5/5**

The response correctly recognizes that the user's location is unknown and avoids converting a possible inference into a factual claim.

### Integration

**Response A — 2/5**

Although the response references a location associated with the user's previous activity, it applies that information incorrectly.

**Response B — 5/5**

The response incorporates the user's interest in Lisbon naturally while maintaining appropriate uncertainty about their actual location.

### Helpfulness

**Response A — 2/5**

The suggestions could be useful to someone in Lisbon, but they may be irrelevant to the user because the location assumption is unsupported.

**Response B — 4/5**

The response does not immediately provide activity suggestions. However, its clarifying question is appropriate because the missing location is necessary for reliable recommendations.

### Accuracy

**Response A — 1/5**

The response presents an unverified personal claim as fact.

**Response B — 5/5**

The response accurately represents the limitations of the available context and does not invent personal information.

### Communication Quality

**Response A — 4/5**

The response is concise, natural, and easy to understand, despite its substantive grounding error.

**Response B — 5/5**

The response is clear, conversational, appropriately cautious, and easy to act upon.

## 6. Side-by-Side Preference

**Final Decision: Response B is significantly better.**

### Evidence-Based Rationale

Response B is significantly better because it correctly recognizes that the user's location is unknown and avoids making unsupported assumptions based on previous activity.

Response A incorrectly states that the user lives in Lisbon, even though the available context only indicates an interest in the city through flight searches and travel-related videos. This represents a grounding failure, as the model treats an inferred location as a confirmed fact.

In contrast, Response B uses the available context appropriately, acknowledges uncertainty, and asks a relevant clarifying question before providing location-specific recommendations.

Although Response B does not immediately suggest activities, requesting the user's location is justified because this information is essential to fulfilling the request accurately.

Overall, Response B demonstrates stronger grounding, more natural personalization, and better alignment with the user's intent.

## 7. Identified Quality Issues

| Issue | Response | Severity |
|---|---|---|
| Unsupported residential location | A | High |
| Incorrect inference from activity history | A | High |
| Potentially irrelevant recommendations | A | Medium |
| No immediate activity suggestions | B | Low |

## 8. Key Evaluation Insights

This case demonstrates several important principles:

1. Personalization must be grounded in reliable evidence rather than assumptions.
2. Search and viewing activity may indicate interests without establishing personal facts.
3. A natural-sounding response can still contain serious grounding errors.
4. Clarifying questions can improve helpfulness when essential context is missing.
5. Response quality should be assessed across multiple dimensions rather than fluency alone.

## 9. Evaluation Limitations

This case uses two manually constructed example responses rather than outputs captured from a live AI model.

The scenario is a single-turn evaluation. It does not demonstrate multi-turn performance, real Google account integration, or verification of model debug information.

The ratings are qualitative judgments based on the project's independent evaluation rubric.

## 10. Privacy and Data Integrity

All personal information in this case is fictional.

No actual Google Search history, YouTube activity, Gmail content, or private conversations were accessed.

This is an independent portfolio exercise and is not an official Google, Gemini, or Turing evaluation.

---

**Evaluator:** Douglas Willer  
**Project:** AI Response Quality Evaluation  
**Status:** Completed — Synthetic Evaluation Case
