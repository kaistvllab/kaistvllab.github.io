In the real world, there are a huge number of tasks that may or may not be correlated to each other. Learning multiple tasks is a fundamental ability of human beings, and learning one task is potentially beneficial to learning other tasks. Thanks to the ability to transfer knowledge across tasks, humans can quickly learn extensive and diverse tasks.

Multi-task learning is a machine learning paradigm where a model learns multiple tasks together by exploiting their commonalities to learn each task faster and better. In a typical multi-task learning framework, a model solves multiple tasks simultaneously by producing multiple outputs for every single input. By collecting learning signals from different tasks together, the model learns each task more efficiently and becomes robust to overfitting.

Meta-learning has a similar motivation with multi-task learning but takes a different strategy. In this framework, a model solves a series of tasks sequentially and *learns to learn* unseen tasks with a few examples. As deep learning models require a lot of data and computation resources to learn a single task, there has been a growing interest in meta-learning recently.

- **Multi-Task Neural Processes** ([ICLR'22](https://arxiv.org/abs/2110.14953))

	This work combines multi-task and meta-learning paradigms by developing a meta-learner that learns multiple tasks together efficiently. We extend Neural Processes, a meta-learning method that can flexibly adapt to an unseen task by observing a few examples from the task. We extend this framework to adapt to a *set* of multiple tasks jointly by incorporating global knowledge across all tasks as well as knowledge specific to each task. This framework, *Multi-Task Processes*, can exploit a various types of correlation in real-world data, such as time-series of daily weather attributes or pixel-aligned visual modalities.

