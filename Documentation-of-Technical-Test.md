The GitHub for both exercises is https://github.com/Kygens/amd.
A second GitHub for testing purpose only https://github.com/Kygens/amd-test.
# GitHub Action for Python Virtual Environments
The goal is to create an Action on GitHub. It should have some parameters including
python version, requirements, constraints and run shell commands.
It can be broken down on multiple steps:
1. Setup python with https://github.com/actions/setup-python. On the CI file, we can
directly copy the setup from the marketplace and select meaningful parameters
(i.e., python-version and cache).
2. Create the requirements and constraints files.
3. On the yaml configuration file, create and activate a virtual environment in
python, then install the requirements and constraints.
4. Run shell commands (e.g., hello world).
To follow some best practices, some tools were also added (i.e., black , isort and
flake8 ).

Remark: the use of https://github.com/syphar/restore-virtualenv could have been
possible to create a virtual environment. However, it is not maintained any longer.

# GitHub Action for notifying mentioned PRs
The goal is to link pull requests with the task box and tick it when the PR is merged.
In this section, consider that we have two repositories: A and B with respectively PR
A and PR B. The former is always mentioned in PR B (i.e., PR A is merged and PR B
has a task box that should be ticked).

The method chosen is:
1. Get the PR number of PR A, the repository’s name (A) and the URL of PR A with
that;
2. Get all the content of PR A;
3. Get the URL of PR B;
4. Get the body of PR B (task box);
5. Tick the task box by changing [ ] to [x] ;
6. Patch the content of PR B.

First, we should understand how to use GitHub Actions and link the different
repositories. There are many reasonings, here are some:
1. Make only one GitHub Action on repository B.
2. Make Actions for every repository used (i.e., A and B).
3. Make Actions for every repository used except the one mentioning other PRs
(i.e., PR A).
The first one is difficult because B needs to know when PR A is merged.
The second one is possible, because B can launch a child workflow in A when PR B
mentions PR B (with issue_comment ). But, it has no control over PR A being merged,
so it is not very useful.
The last option was chosen because when PR A merges, the Action will tick the box
of PR B.

It is simpler to use the GitHub API than scraping pages. When looking at the
documentation, and checking everything that was needed (URL of both PRs), finding
PR B in the API of repository A was difficult. We could eventually find it in
the Timeline [1] path. With that, we could extract the pull request (PR B) with its body
(task box content). The solution was then to extract all the information needed and
tick the box where we wanted.

Many problems came across:
1. Figuring out how to use jq https://github.com/jqlang/jq to extract all the
necessary data (syntax and options).
2. Patching the new data by updating a PR with curl [2].
3. Creating a Personal Access Token (PAT[3]) was needed to write on the other
repository because GITHUB_TOKEN was not enough.
This method works, but still has flaws that need to be corrected. The two main edge
cases are:
1. When there is many tasks boxes in the comment. (better grep)
2. When PR A is mentioned in other PRs than PR B (i.e., PR C, PR D, etc.). (not
only jq[1] but all and iterate)

[1]: https://docs.github.com/en/rest/issues/timeline?apiVersion=2022-11-28
[2]: https://docs.github.com/en/rest/pulls/pulls?apiVersion=2022-11-28#update-a-pullrequest
[3]: https://github.com/orgs/community/discussions/24770