## Dummy Alert 
TL;DR - This helps us work together on the same _central_ Unreal project. Create different "checkpoints" of that central project that only you work on to add something new, then merge that checkpoint back into the central project when you are finished adding your fancy new feature, so the rest of the team can access it.

## Tech We use
* **Git** is a popular version control system used by small teams. It's lightweight, easy to set up, and works well for code-based assets (like Blueprints, C++, etc.).

* **Git LFS** is an extension that handles large binary files (e.g., .uasset, .umap files) efficiently, which is essential for Unreal Engine projects since maps and assets can be quite large. Traditional Git repositories are optimized for handling text files (like source code) and are inefficient at storing large binary files so we use this.

## Why we use it
Git + Git LFS is great for small teams already familiar with Git, with lightweight setup and good for code-heavy projects. It works well with services like GitHub or GitLab.


## Why Git + Git LFS and not Perforce (The other common version control solution)
* Perforce Requires setup and sometimes a dedicated server.
* Learning curve, especially for teams used to Git.
* Can be costly, though they offer free licenses for small teams so shouldn't matter to us

## Cons to Git + Git LFS 
* Not as robust for binary file merging (conflicts with .umap or .uasset can be tricky). <- I hope this doesn't fuck us 
* Can require setup and discipline to avoid issues with large files
