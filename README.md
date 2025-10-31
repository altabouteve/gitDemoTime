# gitDemoTime
Nov 2025 Software Engineering Demo
Lets do a demo with command line git!

## List of commands

```
git add <filename>              
git add -A									# Add all changes to stage
git commit -m "<msg>"						# committed staged changes w/ msg

git checkout -b <branchName>				# Create and Checkout new Branch
git checkout <branchName>					# Checkout existing branch

git status									# I need some help here! Show me details.
git log										# List of Commits

git merge <branchName>			#					
git push <remoteName> <branchName>			# <remoteName> e.g., origin <branchName> what we're pushing, e.g., dev
git fetch <remoteName>
git pull <remoteName> <branchName>
git tag -a '<annotation of vsn #> -m <msg>	# 'v1.0.0' for example
git push <remoteName> --tags						# pushes tags to our master
```