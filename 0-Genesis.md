## Two week Sprints
An idealistic fully featured concept was fleshed out in the README. Now the task is to scale back into two week sprints.

### Sprint 1 

Time start 4 May
Time finish 18 May

Tasks
Create functional basic app with
- beer recipe list from Punk API, tap on a card and it expands to a new page with the details of the recipe
- basic sorting
- store favourites
- search for a specific beer recipe
Use TDD approach to check functionality

just make it look ok

But once the above complete add Paper aka Material theme

- add menu with ‘About’ ‘beer recipe’ and ‘theme’ screens to jump to
- design theme as a light/dark option to be toggled for now

Review




### Issues so far

Bizarrely getting GitHub to behave was a chore. This is likely due to having multiple accounts and they are conflicting. 

I created a new SSH key via

` $ ssh-keygen -t rsa -b 4096 -C "tom@appijumbo.com"`

called the file id_github

put it into the .ssh directory
`$ mv id_github .ssh/id_github`
`$ mv id_github .ssh/id_github.pub`

add the key to the system 
`$ eval `ssh-agent -s``
`$ ssh-add ~/.ssh/id_github`

However 
`$ git push origin main`

wouldn’t work because it seem locked in the wrong account

Tried 
`$ git config –local “tom@appijumbo.com”`

but this didn’t work


As a work around made myself a collaborator
So appijumbo is where the repo is but tomsstuff101 has been made a collaborator

Now 
`$ git push origin main `
works