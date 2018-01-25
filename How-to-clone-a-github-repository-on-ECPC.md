## How to clone a github-repository on ECPC:

### 1. Generate a new SSH key (if you don't already have one)

- $ ssh-keygen -t rsa -b 4096 -C "your_email@thatYouUsedForGithub.com"
- (Creates a new ssh key, using the provided email as a label)

- We strongly suggest keeping the default settings as they are, so when you're prompted to "Enter a file in which to save the key", just press Enter to continue.

- You'll be asked to enter a passphrase.

- After you enter a passphrase, you'll be given the fingerprint, or id, of your SSH key

### 2. Add your key to the ssh-agent:

- $ ssh-agent /bin/sh
- $ ssh-add ~/.ssh/id_rsa
- $ exit


### 3. Add your SSH key to your github-account

Go to the github website. In the top right corner of any github-page, click your profile photo, then click Settings.
In the user settings sidebar, click SSH keys.
Click Add SSH key.
Paste the output of "$ cat ~/.ssh/id_rsa.pub" to the field.
Click Add key.
Confirm the action by entering your GitHub password.

### 4. Test the connection
Open Terminal on ECPC and enter:

- $ ssh -T git@github.com
- This attempts to ssh to GitHub
- You may see this warning:

- 'The authenticity of host 'github.com (207.97.227.239)' can't be established. RSA key fingerprint is 16:27:ac:a5:76:28:2f:23:69:1b:56:42:df:48. Are you sure you want to continue connecting (yes/no)?'
- Verify the fingerprint in the message you see matches the following message, then type yes:

- If you get "Hi username! You've successfully authenticated, but GitHub does not provide shell access." everything worked.

### 5. Clone a repository

- Chose a folder. 
- $ git clone git@github.com:AKEngels/CAST.git
- enter your password (for the ssh key, not github)
- git pull
- happytime

______

VIA: https://help.github.com/articles/generating-ssh-keys/#platform-linux and http://unix.stackexchange.com/questions/48863/ssh-add-complains-could-not-open-a-connection-to-your-authentication-agent