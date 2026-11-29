# Process Panel

Process Panel helps a developer find and stop development servers, applications, and workers running on their computer.

## Language

**Project**
A local source code directory that can have multiple independent **Runs**. Each Git worktree is one **Project**. Outside Git, the nearest directory with a `package.json` defines the **Project**.

**Run**
One invocation of a development or application command for a **Project**, together with the processes it starts.

**Active Run**
A **Run** with a development or application process that is still running. A background worker can keep a **Run** active by itself.

**Active Project**
A **Project** with at least one **Active Run**.
