
In order to login and use the Kabanero CLI, you must create a Github Team, add team members, and map the team to your Kabanero Instance,

### Before you Begin:
Install the Kabanero operator. See https://kabanero.io/docs/ref/general/#scripted-kabanero-foundation-setup.html


### Procedure to set up the Kabanero command-line-service:

#### Set up GitHub teams for your organization as described [here](https://help.github.com/en/articles/organizing-members-into-teams)

#### Map GitHub teams to security groups.
* A user must be a member of at least one github team, or login will fail. 
* Define environment variables in this format: 
     * The name of `teamsInGroup_admin` (admin is the role name protecting all Kabanero microservice endpoints). This is `teamsInGroup_admin` is required key name in the configMap, it should not be altered.
     * A value of a comma separated list of teams.
* Be sure to use the fully qualified name, i.e. "github-team-name@org"    
* Example:  For the team myproject-admins@org to be in the admin and operator groups, and the team "test-team@org" to be in the operator group, specify two environment variables:
         
    `teamsInGroup_admin="myproject-admins@org"`
     (future: `teamsInGroup_operators="test-team@org"`)
 
* Define the environment variables using a config map, for example:
    
    `oc create configmap role-config --from-literal=teamsInGroup_admin=myproject-admins@org`
      

#### Configure AES Encryption key: 

   - create a kube secret
   - edit deployment.yaml to include it, two methods (modify yaml as per below and apply):
      - OKD console->applications->deployments->Kab microservice instance->configuration tab->actions->Edit yaml, edit and save
      - kubectl get pods kab_pod_instance -o yaml  (modify and apply)
     
   - create a kube secret to hold the key  

        `oc create secret aesencryptionkey --from-literal=AESEncryptionKey=my_secret_key`

        (note: replace my_secret_key with a randomly generated unique value)
  
 - note: have the script generate a random secret per install so todd doesn't need to do this see: https://github.com/kabanero-io/kabanero-operator/issues/136
 

#### Update deployment.yaml for Kabanero instance

- to consume the secret and the configmap for group mapping.

        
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

- Deploy yaml into Kabanero instance through apply or the OKD console        

#### Customize the GitHub URL
   *  If using a private GitHub server, use a config map to set the environment variable github_api_url. For example, github_api_url=https://api.github.mycompany.com
   *  The docker image will need to be modified to store the private server's public TLS key. Fixing this in https://github.com/kabanero-io/kabanero-security/issues/20 
