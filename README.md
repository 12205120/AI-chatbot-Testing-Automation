# AI-chatbot-Testing-Automation
import json
import pandas as pd
import re
import random
from datetime import datetime

print(" All libraries imported successfully")

def chatbot_api(user_message):
    responses = {
        "hi": "Hello! How can I help you today?",
        "what is your name": "I'm ConversAI, your smart assistant.",
        "bye": "Goodbye! Have a great day!",
        "thanks": "You're welcome! 😊",
        "help": "Sure, I can help you with product info, pricing, or registration."
    }
    default_response = "I'm sorry, I didn’t understand that. Can you rephrase?"
    return responses.get(user_message.lower().strip(), default_response)

test_cases = [
    {"id": 1, "input": "hi", "expected": ["hello", "help"]},
    {"id": 2, "input": "what is your name", "expected": ["conversai", "assistant"]},
    {"id": 3, "input": "bye", "expected": ["goodbye", "great"]},
    {"id": 4, "input": "help", "expected": ["help", "product", "pricing"]},
    {"id": 5, "input": "thanks", "expected": ["welcome", "😊"]},
    {"id": 6, "input": "xyz", "expected": ["sorry", "understand"]}
]

results = []

for case in test_cases:
    user_input = case["input"]
    expected_keywords = case["expected"]
    response = chatbot_api(user_input)
    response_lower = response.lower()
    passed = any(keyword in response_lower for keyword in expected_keywords)

    results.append({
        "Test_ID": case["id"],
        "Input": user_input,
        "Response": response,
        "Expected_Keywords": expected_keywords,
        "Status": "PASS" if passed else "FAIL",
        "Timestamp": datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    })

df_results = pd.DataFrame(results)
print(" Test Results:")
display(df_results)

total = len(df_results)
passed = len(df_results[df_results["Status"] == "PASS"])
failed = total - passed

print(f"\n✅ Test Summary: {passed}/{total} Passed, {failed} Failed")

if failed > 0:
    print("\n❌ Failed Test Cases:")
    display(df_results[df_results["Status"] == "FAIL"])

df_results.to_csv("chatbot_test_report.csv", index=False)

bug_log = df_results[df_results["Status"] == "FAIL"][["Test_ID", "Input", "Response"]]
if not bug_log.empty:
    bug_log["Bug_Description"] = "Response missing expected keywords."
    bug_log.to_csv("bug_log.csv", index=False)
    print("\n Bug log created: bug_log.csv")
else:
    print("\n No bugs found in this test run!")

print("\n Files saved: chatbot_test_report.csv, bug_log.csv (if any failures)")

