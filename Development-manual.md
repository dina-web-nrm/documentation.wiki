

# Using Git and Github (checklist)

The aim of this workflow is to 

- Reduce bugs in conflict situations
- Keep the commit history clean
- Spread knowledge and increase code quality through reviews

**Developer**

- Make a new branch, name it {developerFirstName}/{descriptive-branch-name}
   - Pull and switch to that branch
- Do development
- Test (manual and/or automatic)
- Commit changes to that branch
   - Write concise and descriptive commit messages:
   - Start with a verb
   - Use present tense (e.g. “Rename X”, not “Renamed X”)
- Push to Github
- Do a merge request (= pull request)
   - Do this on github, add comment describing what you did if needed
   - Check that Travis tests are passing
      - If not, fix these and... (WHAT?)
   - Assign to someone to review
   - Notify reviewer on Slack 

**Reviewer**
- Review with a focus on architecture, bugs and naming improvements. 
- Add comments and requests changes as needed.
   - Developer makes imporovements as new commits, naming the commit with "fixup! {old commit message}"
   - Developer squashes commits (HOW?)
   - Developer notifies reviewer again
- Rebase (WHO, HOW?)
   - `git pull` & `git rebase -i master`
- Merge to master
- Delete branch when merge is successful
