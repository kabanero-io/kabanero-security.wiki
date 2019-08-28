
Todd needs to set up the CLI backend app:

Configure security groups and map them to Github teams:
   - create a kube configmap
   - edit deployment.yaml to include it (how does Todd find deployment.yaml???)

Configure AES encryption key:
   - create a kube secret
   - edit deployment.yaml to include it (how does Todd find deployment.yaml???)
   - todo: have the script generate a random secret per install so todd doesn't need to do this.

Configuring the teams:

    * Map GitHub teams to security groups. 
        * Set up GitHub teams for your organization as described [here](https://help.github.com/en/articles/organizing-members-into-teams)
        * Next define environment variables that specify what security groups each team is in.
        * A user must be a member of at least one defined team, or login will fail. 
        * Define environment variables in this format: 
             * A name of teamsInGroup_(group name) 
             * A value of a comma separated list of teams.
        * Be sure to use the fully qualified name, i.e. "team name and-id@org"    
        * Example:  For the team all-ibmers@IBM to be in the admin and operator groups, and the team "test team@XYZ" to be in the operator group, specify two environment variables:
            * teamsInGroup_admin="all-ibmers@IBM"
            * teamsInGroup_operators="all-ibmers@IBM,test team@XYZ"

    * Old, deprecated way to map GitHub teams to security groups, not recommended:
        * You'll define environment variables with a name of groupsForTeam_(team name) 
           and a value being a comma separated list of groups.
        * Be sure to use the fully qualified name, i.e. team_name@org.
        * If your team name contains any nonalphanumeric characters, replace them with an underscore (_).
        * Example:  For the team all-ibmers@IBM to be in the admin and operator groups, specify  groupsForTeam_all_ibmers_IBM=operator,admin
