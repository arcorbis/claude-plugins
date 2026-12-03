---
name: persist-decision
description: 'Records an answer of the owner where it lasts, as one short comment on the issue it concerns and, when the rule outlasts the issue, as a docs change to the rules document of the repository or the document it governs. Use when the owner answers a question, decides, chooses between options, corrects a rule, or says "remember this", "from now on", "always", "never".'
---
# persist-decision

## Steps

1. Read `docs/workflow.md` of the current repository: the sections Project, Status, Issue kinds, Rules and Comments ([contract](../../docs/workflow-data.md)). When the file or a section is missing, stop and tell the owner which one. Take no value from another repository or from memory.
2. Identify the issue the answer concerns, among the kinds of Issue kinds. A question on a parent issue goes there; one on a child goes on the child.
3. Post one comment of three lines at most ([command](../../references/issues.md#comment-on-an-issue)). State the meaning of the decision, not the owner's words. The comment follows the format of the section Comments.

   ```
   Decision (owner, YYYY-MM-DD): <the decision's meaning in one sentence>.
   Effect: <what changes in the scope, the design or the rule>.
   ```

4. When the answer settles an issue whose Status has the role blocked or needs decision, set the Status the contract gives for the next role ([command](../../references/project.md#set-status-and-size)). In a session that cannot reach the project, post the comment that the section Comments gives for a project change.
5. When the rule applies to every later change, deliver it as the section Rules states: a docs change to the rules document or to the document it governs, as a step of the current work or as a pull request of its own that the owner approves.
6. Write no project fact to local agent memory. Memory holds the owner's working preferences only.
