# Deploy backend

## Step 1: Create a Digital Ocean droplet

## Step 2: Clone the repo and create deploy user

### Create a key and associated with GitHub

To be able to download the code from the server, it is needed a keyfile.

```
ssh-keygen -t rsa
cat ~/.ssh/id_rsa.pub
``` 

Copy the output of the last command as the input for a new Deployment Key in GitHub.

## Step 3: Create the deploy keys

In your local machine, do:

```
ssh-keygen -t rsa 
ssh deploy@<serverIP> mkdir -p .ssh
cat .ssh/id_rsa.pub | ssh deploy@<serverIP> 'cat >> .ssh/authorized_keys'
```

**Do not assign password to the key**.

Now we can access the server with deploy user without using the password, only having the key.

## Step 4: Deploy using Travis

### Travis

To install Travis CLI.

```
sudo apt install ruby ruby-dev gcc libffi-dev make
sudo gem install travis

travis login
travis encrypt-file deploy-key --add
```