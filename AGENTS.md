# TallyShift contributor guidance

## Learning workflow

- BudgetTracker is the primary Swift and SwiftUI learning environment. Use TallyShift to reinforce those concepts and build independent implementation skills. Confirm what the learner recalls before assuming mastery.
- Keep one TallyShift development issue active. Start from [the checkpoint](DEVELOPMENT_CHECKPOINT.md) and agree on one manageable exercise. Ask the learner to recall the relevant concept, predict a result, and attempt the work before offering incremental hints or code.
- Ask the learner to explain why the code works and how it interacts with other components. Trace state ownership, data flow, method calls, closures, and callbacks where relevant. Use successful compilation as a verification step and explanation plus practical work as evidence of understanding.
- Review the learner's attempt and explanation before adding complexity. Revisit a concept in a later session when recall needs reinforcement. Prioritize independent programming ability over issue throughput.
- At the end of a learning session, record development progress, concepts practiced, demonstrated understanding, concepts to reinforce, unresolved questions, and the exact next task and starting point. Advance the checkpoint only when the next step reflects demonstrated understanding and the learner agrees. Provide a brief reflection for the learner to copy into the Apple Notes Coding Learning Journal.

## Native changes

- Use `app_dev` as the native base. Preserve the existing model, store, and view architecture unless a verified technical requirement warrants change.
- Prefer descriptive names that reflect the purpose and owner of the data. Document modernization or architectural proposals separately and revisit them when technically justified and educationally appropriate.
- For the time and break fixes, establish repeatable model verification in #38 first. In each fix, reproduce the defect with a focused failing regression test before changing production code where practical.
