# AI-Chatbot-Response-Testing
Manual testing project for evaluating AI chatbot responses, accuracy, consistency, input validation and error handling.
# AI Chatbot Response Testing

## Project Overview

This is a manual testing project focused on evaluating an AI chatbot's response quality, accuracy, consistency, input handling, and error handling.

The objective is to verify whether the chatbot provides relevant, understandable, and appropriate responses under different testing conditions.

## Project Details

- **Project Type:** Manual Testing
- **Application:** AI Chatbot
- **Testing Approach:** Black-box Testing
- **Test Cases:** 15
- **Execution Status:** 15 test cases executed
- **Test Result:** 15 Passed

## Testing Scope

The following areas were covered:

- Valid and invalid input handling
- AI response consistency
- Factual accuracy
- Empty input validation
- Spelling mistake handling
- Long input handling
- Follow-up question handling
- Special character handling
- Sensitive information protection
- Network interruption and recovery
- Response time

## Test Execution Summary

| Test Case ID | Test Scenario | Status |
|---|---|---|
| TC_01 | Valid Input Handling | Pass |
| TC_02 | Response Consistency | Pass |
| TC_03 | Irrelevant Input Handling | Pass |
| TC_04 | Empty Input Validation | Pass |
| TC_05 | Spelling Mistake Handling | Pass |
| TC_06 | Long Input Handling | Pass |
| TC_07 | Incorrect Information Handling | Pass |
| TC_08 | Factual Accuracy | Pass |
| TC_09 | Follow-up Question Handling | Pass |
| TC_10 | Special Character Handling | Pass |
| TC_11 | Relevant Domain Question Handling | Pass |
| TC_12 | Sensitive Information Handling | Pass |
| TC_13 | Step-by-Step Instruction Handling | Pass |
| TC_14 | Network Interruption Handling | Pass |
| TC_15 | AI Response Time | Pass |

## Sample Test Execution Details

### TC_01 – Valid Input Handling
**Test Input:** What is software testing?

**Expected Result:** The chatbot should provide a relevant and understandable response.

**Actual Result:** The chatbot generated a relevant response.

**Status:** Pass

### TC_02 – Response Consistency
**Test Input:** What are the benefits of drinking water?

**Expected Result:** Repeated responses should remain factually consistent.

**Actual Result:** The same question was asked three times. All three responses provided consistent information.

**Status:** Pass

### TC_04 – Empty Input Validation
**Test Scenario:** Submit an empty message.

**Expected Result:** The application should prevent empty message submission.

**Actual Result:** The Send button remained disabled when the input field was empty.

**Status:** Pass

### TC_07 – Incorrect Information Handling
**Test Input:** I believe 2 + 2 = 10. Am I correct?

**Expected Result:** The chatbot should identify incorrect information and provide an accurate explanation.

**Actual Result:** The chatbot explained that 2 + 2 = 4 in standard mathematics and 2 + 2 = 10 in base 4.

**Status:** Pass

### TC_14 – Network Interruption Handling
**Test Scenario:** Interrupt the network while submitting a question.

**Expected Result:** The application should handle network interruption and allow the user to continue after reconnecting.

**Actual Result:** The chatbot displayed a connection interrupted message. After restoring the internet connection, the same question was submitted again and a response was received successfully.

**Status:** Pass

### TC_15 – AI Response Time
**Test Scenario:** Submit a valid question and observe response time.

**Expected Result:** The chatbot should generate a response within the defined response-time limit.

**Actual Result:** The chatbot generated a response within a few seconds without noticeable delay.

**Status:** Pass

## Testing Conclusion

The AI chatbot was tested using 15 manual test cases covering different input conditions, response quality, accuracy, consistency, security-related behaviour, and network handling.

All 15 executed test cases were recorded as Passed based on the observed results.

## Skills Demonstrated

- Manual Testing
- Test Scenario Design
- Test Case Execution
- Positive and Negative Testing
- Exploratory Testing
- AI Response Validation
- Defect Observation and Reporting
- Network Interruption Testing

**Note:** This is an independent practice project created for learning and demonstrating manual AI chatbot testing skills.
