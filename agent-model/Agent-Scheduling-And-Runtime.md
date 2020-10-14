# Agent Scheduling And Runtime

The purpose of FPMAS is to distribute agent execution among "processes". To
achieve this, the following components are used :
- [Task](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1scheduler_1_1Task.html)
  : a minimalist runnable component.
- [Job](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1scheduler_1_1Job.html)
  : a set of `Tasks` to execute.
- [Scheduler](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1scheduler_1_1Scheduler.html)
  : used to plan execution of `Jobs`.
- [Runtime](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1runtime_1_1Runtime.html)
  : used to execute scheduled jobs for a given number of iterations.

More precisely, the behavior of each
[Agent](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1model_1_1Agent.html),
implemented through the
[Agent::act()](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1model_1_1Agent.html#a038600989efe7ceb1fc5afce1c87de45)
method, is considered as a `Task` (see
[AgentTask](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1model_1_1AgentTask.html)).
`Agents` are then organized into
[Groups](https://fpmas.github.io/FPMAS/classfpmas_1_1api_1_1model_1_1AgentGroup.html).
Each `Group` is associated to a `Job` containing associated `Tasks` of all
`Agents` in the `Group`.

# Next step

Our `Agents` are still very simple, since they can't interact or communicate
with others.

In order to create relations between `Agents`, read the [[Distributed Graph]]
guide to understand how FPMAS represents `Agents` and how this allow them to
interact.
