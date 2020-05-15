# GitHub Access with 2FA
Highly recommend enabling 2FA with GitHub, preferably with something more reliable than SMS. Most of us use Authy (https://authy.com/) and some use Yubikeys (https://www.yubico.com/). Unfortunately, this disables the use of you username/password to authenticate when pushing to your repos from the cli. Instead you have to use a username/acces token, which is inconvenient.

To solve this:
1) Ensure you have libsecret on your machine (https://discussion.fedoraproject.org/t/attention-git-credential-libsecret-for-storing-git-passwords-in-the-gnome-keyring-is-now-an-extra-package/18275?u=rugk).
2) Configure git to use libsecret (`git config --global credential.helper libsecret`). The top answer here has a comment about configuring this on macos, haven't tested it myself (https://stackoverflow.com/questions/5343068/is-there-a-way-to-cache-github-credentials-for-pushing-commits/18362082#18362082)
3) Generate a GitHub token (https://help.github.com/en/enterprise/2.17/user/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line).
4) Push to your repo. Enter the username and access token when prompted for the username and password, respectively.

I recommend creating one token per device, this way, if you lose your device (or suspect some breach) you can deactivate the token for the device without preventing you from working with your other devices.