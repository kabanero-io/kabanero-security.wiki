
Todd needs to set up the CLI backend app:

Configure security groups and map them to Github teams:
   - create a kube configmap
   - edit deployment.yaml to include it (how does Todd find deployment.yaml???)

Configure AES encryption key:
   - create a kube secret
   - edit deployment.yaml to include it (how does Todd find deployment.yaml???)
   - todo: have the script generate a random secret per install so todd doesn't need to do this.

If not using github.com, customize the GitHub URL

Configuring the teams:

    * Map GitHub teams to security groups. 
        * Set up GitHub teams for your organization as described [here](https://help.github.com/en/articles/organizing-members-into-teams)
        * Next define environment variables that specify what security groups each team is in.
        * A user must be a member of at least one defined team, or login will fail. 
        * Define environment variables in this format: 
             * A name of teamsInGroup_(group name) 
             * A value of a comma separated list of teams.
        * Be sure to use the fully qualified name, i.e. "team name and-id@org"    
        * Example:  For the team myproject-admins@org to be in the admin and operator groups, and the team "test team@XYZ" to be in the operator group, specify two environment variables:
            * teamsInGroup_admin="myproject-admins@org"
            * teamsInGroup_operators="myproject-admins@org,test team@org"
 
   * Define the environment variables using a config map, for example:
        * `oc create configmap role-config --from-literal=teamsInGroup_admin=myproject-admins@org`
      

 Configure AES Encryption key: 
    * (In the future this may be performed automatically by the install script.)
    * Create a kube secret to old the key  
        * `oc create secret aesencryptionkey --from-literal=AESEncryptionKey=my_secret_key`
        (note: please replace my_secret_key with a randomly generated unique value)

 Customize the GitHub URL
   *  If using a private GitHub server, use a config map to set the environment variable github_api_url. For example, github_api_url=https://api.github.mycompany.com
   *  The docker image will need to be modified to store the private server's public TLS key.  
 

 Update deployment.yaml to consume the secret and the configmap for group mapping.

        ```
        spec:
          containers:
          - env:
            - name: AESEncryptionKey
              valueFrom:
                secretKeyRef:
                  key: AESEncryptionKey
                  name: aesencryptionkey
            - name: teamsInGroup_admin
              valueFrom:
                configMapKeyRef:
                  key: teamsInGroup_admin
                  name: role-config
            - name: teamsInGroup_operators
              valueFrom:
                configMapKeyRef:
                  key: teamsInGroup_operators
                  name: role-config
        ```


