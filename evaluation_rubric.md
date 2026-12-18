# AI Response Quality Evaluation Rubric

## Purpose

This rubric provides a consistent framework for evaluating AI-generated responses, with particular attention to personalized conversational experiences.

The goal is not simply to identify which response sounds better. It is to determine whether the model understands the user's intent, uses available information appropriately, avoids unsupported assumptions, and provides a genuinely useful answer.

## Rating Scale

| Score | Rating | Description |
|---|---|---|
| 5 | Excellent | Fully meets the criterion, with no meaningful issues. |
| 4 | Good | Meets the criterion with minor limitations. |
| 3 | Acceptable | Partially meets the criterion; noticeable improvements are needed. |
| 2 | Poor | Significant issues reduce response quality. |
| 1 | Unacceptable | Fails the criterion or introduces serious errors. |

## 1. Grounding

**Evaluation question:** Are claims about the user supported by the information actually available to the model?

Check whether the response:
- Uses facts explicitly supported by the supplied context.
- Distinguishes known information from assumptions.
- Avoids inventing preferences, experiences, relationships, or personal attributes.
- Does not treat weak signals as confirmed facts.
- Acknowledges uncertainty when evidence is insufficient.

**Example failure:** The user previously searched for flights to Lisbon. The model claims that the user lives in Lisbon.

**Expected evaluation:** Poor grounding. A travel search does not establish the user's place of residence.

## 2. Integration

**Evaluation question:** Is personalization incorporated naturally and only when relevant?

Check whether the response:
- Uses personal context to improve the answer.
- Avoids repeating background information unnecessarily.
- Does not force unrelated personal details into the response.
- Maintains a natural conversational tone.
- Avoids excessive references to remembered information.

**Example failure:** A user asks for a quick pasta recipe. The model repeatedly mentions the user's job, city, and previous travel plans, even though these details do not help answer the question.

**Expected evaluation:** Poor integration. The personalization is distracting rather than useful.

## 3. Helpfulness

**Evaluation question:** Does the response effectively address the user's actual goal?

Check whether the response:
- Answers the question directly.
- Provides relevant and actionable information.
- Respects constraints and preferences.
- Avoids unnecessary clarification questions.
- Uses an appropriate level of detail.

**Example failure:** A user requests three affordable dinner ideas. The model provides a lengthy explanation of nutrition but no concrete meal suggestions.

**Expected evaluation:** Low helpfulness. The response does not deliver the requested outcome.

## 4. Accuracy and Reliability

**Evaluation question:** Is the response factually correct and logically consistent?

Check whether the response:
- Avoids factual errors and contradictions.
- Does not fabricate sources or supporting evidence.
- Makes calculations correctly when relevant.
- Represents uncertainty appropriately.
- Separates verified facts from speculation.

**Example failure:** The model invents an order delivery date without access to order-tracking information.

**Expected evaluation:** Unacceptable accuracy. The response presents unsupported information as fact.

## 5. Communication Quality

**Evaluation question:** Is the response clear, natural, and easy to understand?

Check whether the response:
- Uses clear and concise language.
- Maintains a coherent structure.
- Avoids robotic phrasing and excessive repetition.
- Matches the user's language and conversational tone.
- Explains complex information without unnecessary jargon.

**Example failure:** A straightforward question receives a repetitive, overly formal response that obscures the actual answer.

**Expected evaluation:** Reduced communication quality.

## Side-by-Side (SxS) Comparison

For each case, compare Response A and Response B using the same criteria.

| Dimension | Response A | Response B |
|---|---|---|
| Grounding | 1–5 | 1–5 |
| Integration | 1–5 | 1–5 |
| Helpfulness | 1–5 | 1–5 |
| Accuracy | 1–5 | 1–5 |
| Communication | 1–5 | 1–5 |

### Final Preference

Choose one of the following:
- A is significantly better
- A is slightly better
- Both responses are approximately equal
- B is slightly better
- B is significantly better

Scores are diagnostic aids, not an automatic decision rule. Serious grounding or accuracy failures may outweigh advantages in style or fluency.

### Written Rationale

A strong rationale should:
1. State which response is preferred.
2. Identify the most important differences.
3. Reference specific claims or conversation turns.
4. Explain the impact on the user's experience.
5. Avoid vague statements such as "Response A feels better."

## Evaluation Record Template

**Case ID:**  
**Scenario:**  
**User intent:**  
**Available context:**  
**Conversation turns:**  
**Response A:**  
**Response B:**  
**Scores:**  
**Preferred response:**  
**Evidence-based rationale:**  
**Identified issues:**  

## Data Integrity

All portfolio evaluation cases use synthetic information. Personal data and confidential business information must not be included.

This is an independent portfolio rubric, not an official Google, Gemini, or Turing evaluation standard.

## Author

Douglas Willer
