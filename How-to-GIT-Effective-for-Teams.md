To use GIT Effectively in a team, I highly recommend adopting these practices.

1. 3 Repositories
1. Branch Constantly

# 3 Repositories
When a project grows beyond a certain size

## The 2 Repositories
Often when you begin a project, you start with a 2 repository setup. Master and Client.

```
insert diagram of the 2 repositories
```

This is a perfectly acceptable way to run a solo project. If you have multiple PCs, such as a desktop and laptop machine, this is a great way to keep your code in sync across computers.

```
diagram of multiple computers as clients of the repository
```

However, as soon as a project crosses the line from solo project to a project with contributors, you should immediately switch to a 3 repository configuration. (Appendix A)

## The 3 Repositories
```
NOTE: These need better names
```

1. Master Repository (Upstream)
2. User Repository (Origin)
3. Client Repository (Local)

```
Diagram showing:
- Master Repo
- User Repo
- Client Repo
```

* Something about all repos being the same.
* Something about multiple computers (Local) being clients of User Repo. Laptop, Desktop.
* Something about Local repos being isolated from everyone
* something about a deployment server being a client of the Master repo


# Branch Constantly

# Appendix A: Migrating a Solo repo to Team repo
brief, and point to a github article on it