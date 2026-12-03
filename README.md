# Customer Support Chatbot (AgentCore)

A support chatbot for a fictional online shop. One system prompt does all the thinking: it decides what kind of message the customer sent, then the bot does one of three things.

1. **Bug report:** the bot collects a description, the steps to reproduce, and the customer's environment, one question at a time. Once it has all three, it files a ticket and tells the customer their ticket ID.
2. **Platform question** (orders, shipping, returns, payments, account): the bot answers using only the shop FAQ.
3. **Anything else**, or anything the FAQ doesn't cover: the bot politely sends the customer to the human support line (1-800-555-0199).

## How it fits together

- `system_prompt.txt` holds the routing rules. The FAQ goes in where `{{FAQ}}` appears, and `create_harness.py` swaps in the contents of `online_shop_faq.md`.
- The AgentCore managed harness runs the conversation and keeps the session going across turns.
- An AgentCore Gateway exposes a Lambda function to the model as the tool `bugreports___create_bug_report`. That Lambda writes each ticket into the DynamoDB table `bug-report-tool-stack-bug-reports`.
- `harness-tests.json` has one test per route. `generate-eval-dataset.py` runs the bot on each test and writes `output_eval_dataset.jsonl`. I uploaded that to S3 and scored it with Bedrock Evaluations (LLM-as-a-judge, Amazon Nova Pro, Correctness metric).

## What went wrong first, and why

### 1. A plain FAQ question created a ticket nobody asked for

My first full test was the question "How long do I have to return an item?" It came back with the right return-policy answer, but the bot also called the bug-report tool and filed a second ticket about an app crash. That crash was from my earlier test conversation. I never mentioned it in this message.

I could see it in the DynamoDB scan: the extra ticket had its environment set to "Unknown" and generic steps, so the bot had filled in the blanks itself. The bot's own reasoning said it saw "two distinct parts" in my message, a bug report and a return question.

My best guess at why: my prompt told the bot to pick a category first, but it never said to only use what the customer says in the current conversation. So the bot treated the earlier crash as unfinished business and handled it again. I can't fully prove that, but the fix points the same way.

**The fix:** I added one sentence near the top of the prompt telling the bot to act only on information the customer has explicitly stated in the conversation, and never to create a bug report for something they haven't described. After rebuilding the harness and asking the return question again, it answered cleanly with no tool call.

### 2. My test file only ran one test

The first time I ran `generate-eval-dataset.py`, it said it wrote 1 line, with a test called `<unique-test-id>`. That's the placeholder text from the template. I had copied the template but hadn't saved my real tests into it. After pasting in the three tests and saving, it wrote 3 lines (`t1_bug_report`, `t2_platform_question`, `t3_other_request`).

### 3. Smaller stumbles

- **First evaluation command failed.** My pasted command wrapped onto a second line and broke the S3 address. Retyping it cleanly fixed it.
- **Evaluations page looked empty.** My console was set to the wrong AWS region. Evaluations only show up in the region where the job was created (us-east-1).
- **Lab credentials expired.** The lab session reset and gave me a brand new AWS account, so I had to redeploy the CloudFormation stacks and rebuild the harness before I could re-run the evaluation.
- **The JSONL file never reached GitHub.** `.gitignore` listed it, so git skipped it. I added it with `git add -f`.
- **My first "uncovered question" tests weren't uncovered.** I tried "do you offer international shipping?" and the bot answered it, which was correct, because FAQ item 6 covers shipping destinations. Password reset is also in the FAQ (item 26). I had to read the FAQ properly to find a question that really isn't there.

## Results

| Run | Correctness score |
|---|---|
| First evaluation (`eval-run-1`) | 0.67 |
| After the prompt fix (`eval-run-2`) | **1.00** |

The tickets saved correctly in DynamoDB, including a real one with ticket ID `a93e736d-78f8-47f5-8767-4cf05dcab7e8`, where the bot asked for the description, then the steps, then the device, and only then called the tool.

For the uncovered-question check, I asked: Do you offer gift wrapping?. The bot did not guess. It handed me to the human support line, as intended. The screenshot is `FAQ_uncovered_question.png`.

## What I learned

- **Routing in a prompt works when the categories are crisp.** "Bug report," "platform question," and "everything else" were enough once I told the bot to choose exactly one.
- **A prompt needs rules about what not to do.** The bug only went away once I told the bot what it must never assume.
- **The bot collects better one question at a time.** Asking for everything at once would have been easier to write, but the step-by-step version felt natural and got complete tickets.
- **The test cases matter as much as the prompt.** My first uncovered-question tests were really covered ones, so they proved nothing. Read the source document before writing the test.
- **The database is the ground truth.** The chat looked fine, but the DynamoDB scan is what showed the bad ticket.

## Limitations, and what I'd do next

- **Only three tests.** A score of 1.00 on three tests is encouraging, but it isn't proof the bot is reliable. I'd add more tests per route, including very short messages and messages that mix topics.
- **The bug-report test is only one turn.** It checks that the bot starts collecting details well, not the whole conversation. A multi-turn test that checks the saved ticket fields against what was said would be stronger.
- **The bot's reasoning is visible.** In the terminal chat, the replies show `<thinking>` text before the real answer. A real customer shouldn't see that, so I'd strip it out.
- **Prompt injection is untested.** The prompt tells the bot not to reveal or ignore its instructions, but I haven't tried to break it.

## Files

- `system_prompt.txt`: the routing and behavior prompt
- `harness-tests.json`: test cases (this is the file the rubric calls `flow-tests.json`; the starter template was named `harness-tests-template.json`)
- `output_eval_dataset.jsonl`: the bot's answers plus reference answers, used for evaluation
- `Project Screenshots/`: bug-report chat, FAQ chats (covered and uncovered), other-request chat, DynamoDB scan, and both evaluation score pages
- `Observations.rtf`: short written notes
- Everything else (`create_harness.py`, `chat.py`, `setup_gateway.py`, the CloudFormation templates, etc.) is the provided starter infrastructure
