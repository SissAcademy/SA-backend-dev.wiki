# Deploy backend

## Step 1: Create a Digital Ocean droplet

TBD (quite easy actually)

## Step 2: Clone the repo and create deploy user

Log inside the new server, you will find the required data inside a mail Digital Ocean sent you when the machine was created.

```
ssh root@<serverIP>
```

Now we will create a deployment user.

```
useradd -s /bin/bash -m -d /home/deploy -c “deploy” deploy
passwd deploy
# if needed
usermod -aG sudo deploy
```

### Create a key associated with GitHub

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