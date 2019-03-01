## What is Git? 
Git is a version control system, and **GitHub** is one of the most popular web-based Git repositories - Assume we're using GitHub for the rest of this document. Git allows developers to simultaneously work on projects while protecting the *code* and *change history* from accidental and malicious changes - the entire history of a Git repository (repo) is fully traceable.

There are a few ways to create a Git repo. You can create one by using Github's UI and following the steps from there, clone an existing repo, or create one on your machine and add it to Github later. The UI is straightforward, and we'll get to cloning a repo later - so for now we'll focus on creating a repo on our own machine. When you create a repo on your personal computer, this is called the **local** repo, and the repo that exists on Github's servers is called the **central** repo. 

<p align="center">
  <img width="45%" src="https://github.com/attlab/Github_Workshop/blob/master/images/central_local_repo.png" alt="Central vs local repository">
</p>

### The Three States of a Repository
The three states of a Git repo are **modified**, **staged**, and **committed**. When making any changes to the code or files in a repo, those changes will be result in a **modified** repo state. Typically, once the changes are complete then the next step is to **stage** those changes and then **commit** them. It's not always necessary to go through the staging step, but often it is useful when you've been working on various parts of a project and are only ready to commit a subset of your work. 

<p align="center">
  <img width="60%" src="https://github.com/attlab/Github_Workshop/blob/master/images/git_states.png" alt="Central vs local repository">
</p>

Before creating your own repo and diving into the git commands, it's important to start thinking about the structure & organization of your repo. It turns out that Git repos are represented as **graphs** (think graph theory). 

## Git Graphs
Although it's not immediately obvious when you first begin using Git, repositories are organized using graphs. These types of graphs are a way to represent and study objects and their relations. In the graph below we see the objects **A**-**G**, and in the case of Git these are called **commits**. The arrows/directed edges are references that point from a commit to its **parent**. This example a project that branched at commit **E** and merged the branch at **G** - there are various reasons for doing this, some of which will become obvious as you work through this document. 

<p align="center">
  <img src="https://github.com/attlab/Github_Workshop/blob/master/images/graph_example.png" alt="Example of a graph with branching used to add a feature.">
</p>

## The  `.git`  Directory
