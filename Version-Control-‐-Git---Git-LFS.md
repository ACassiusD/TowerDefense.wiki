* **Git** is a popular version control system used by small teams. It's lightweight, easy to set up, and works well for code-based assets (like Blueprints, C++, etc.).

* **Git LFS** is an extension that handles large binary files (e.g., .uasset, .umap files) efficiently, which is essential for Unreal Engine projects since maps and assets can be quite large.

Git + Git LFS is great for small teams already familiar with Git, with lightweight setup and good for code-heavy projects. It works well with services like GitHub or GitLab.

TL;DR - This helps us work together on the same project. Create different "checkpoints" of that central projects that only we work on, then merge that checkpoint back into the central project when we finished adding our fancy new feature.