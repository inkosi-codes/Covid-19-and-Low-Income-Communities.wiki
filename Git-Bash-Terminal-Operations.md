## Cloning your branch to your local machine
1. First, Git bash to a location on your computer where you want the cloned folder to reside
2. Then issue the following command to clone your branch:

* (**git clone --branch branchname https://github.com/inkosi-codes/Covid-19-and-Low-Income-Communities.git**)

## Merging you branch up to the main
1. Make sure you have commit all changes to your branch first
2. Switch back to the main branch with (**git checkout main**)
3. Verify you are up-to-date with main (**git pull origin main**)
4. Then perform a merge with (**git merge yourbranchname**)
5. then push the changes (**git push origin main**)

(_**Note**: In the places that have (origin) if it does not work then take it out. The origin just depends on how you entered into the bash session_)

## Updating your branch with main (Terminal Operations)
1. Ensure that your local is up-to-date by first issuing a (**git pull**)
2. Switch over to your branch with a (**git checkout [Branch Name Here]**) 
3. From your branch issue a (**git merge main**)
4. Finally, issue a (**git push**)

(_**Note**: Give it some time before checking back online for changes as it may take a bit_)