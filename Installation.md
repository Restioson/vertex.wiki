# Requirements

- Flatpak
- `org.freedesktop.Platform/[arch]/19.08` runtime
- `gnome-keyring` on the host (KWallet doesn't implement the secret service standard)

# KDE-specific

From the Arch wiki:
> Ensure that the seahorse package is installed, open it ("Passwords and Keys" in system settings) and select View > By Keyring If there is no keyring in the left column (it will be marked with a lock icon), go to File > New > Password Keyring and give it a name. You will be asked to enter a password. If you do not give the keyring a password it will be unlocked automatically, even when using autologin, but passwords will not be stored securely. Finally, right-click on the keyring you just created and select "Set as default".

