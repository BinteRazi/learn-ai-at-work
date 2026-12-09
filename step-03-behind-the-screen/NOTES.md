# Step 03 notes: Behind the Screen

## Scheduled run and ChatGPT comparison

I created an hourly payment reminder task. Its initial attempt failed because the source files were not accessible. Opening the repository root made the source files accessible.

The closest available run result was at 9:22 PM Pakistan time on 9 December 2026. It prepared a detailed reminder-list draft, excluded disputed invoice INV-4199, and flagged PAY-9038, PAY-9037 and PAY-9036 for human review. The draft was saved as `work/reminder-list-run-2.md` only after I gave explicit approval. `work/reminder-list-run-1.md` was preserved unchanged. The accessible history does not show a separate execution stamped exactly 9:30 PM. The scheduled task did not automatically save the output file.

### ChatGPT comparison

- **Status:** completed.
- ChatGPT also prepared the reminder list, and I compared its output with Codex's work. No differences or quality conclusions are recorded here.

## Time spent

4 hours.

## Domain Progress

These percentages describe my progress based on completed chapter work. They are not official exam or Check Yourself results.

| Exam domain | Score |
| --- | ---: |
| 1. Task Definition and Prompting | 75% |
| 2. Output Evaluation and Quality Control | 80% |
| 3. Capability, Model, and Context Selection | 66% |
| 4. Workflow Design and Integration | 85% |
| 5. Configuration and Knowledge Management | 89% |
| 6. Responsible Use, Data Protection, and Governance | 90% |

## Sections to re-read

- Domain 3.
- Domain 4: Build Something section (50%).

## Reflection

1. **What I learned:** I learned how a desk sheet, permissions and policy rules work together to block unsafe actions like emailing customers. I also learned to check AI-generated work against source records and keep human approval for unresolved payment allocations.
2. **What was hard and how I got past it:** The first scheduled attempt could not access the source CSV and policy. Opening the repository root made them accessible, and a later task prepared a detailed draft. I learned to keep unresolved payment allocations flagged for human review before any reminder is sent.
3. **What I will learn next on my own:** I will explore free alternatives or local scheduling workflows and keep practicing how to check AI outputs against source files.
