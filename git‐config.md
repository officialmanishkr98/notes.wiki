# Repository Configuration Guide

This guide explains how to set up a specific name, username, and email for a Git repository by updating the `config` file located inside the `.git` folder. This is particularly useful if you want to override your global Git configuration for a particular repository.

## Steps to Configure Repository-Specific Name, Username, and Email

1. **Navigate to Your Repository**:
   Open your terminal and navigate to the root directory of your Git repository.

   ```sh
   cd /path/to/your/repo
   ```

2. **Open the `.git` Folder**:
   The `.git` folder contains all the configuration files for your repository.

   ```sh
   cd .git
   ```

3. **Edit the `config` File**:
   Open the `config` file in your preferred text editor. This file is used to store configuration settings specific to the repository.

   ```sh
   nano config
   ```

4. **Add the Configuration Settings**:
   Add the following lines to the `config` file to set up the name, email, and username for this repository:

   ```ini
   [user]
       name = officialmanishkr98
       email = officialmanishkr98@gmail.com
   [credential]
       helper = store
       username = officialmanishkr98
   ```

   This configuration does the following:
   - Sets the name to `officialmanishkr98`.
   - Sets the email to `officialmanishkr98@gmail.com`.
   - Stores the credentials and sets the username to `officialmanishkr98`.

5. **Save and Close the File**:
   Save the changes to the `config` file and close the text editor. If you are using `nano`, you can do this by pressing `CTRL + O` to save and `CTRL + X` to exit.

6. **Verify the Configuration**:
   To ensure that your changes have been applied, you can check the current configuration settings with the following command:

   ```sh
   git config --local --list
   ```

   You should see the updated `user.name`, `user.email`, and `credential.username` in the output.

## Summary

By following these steps, you can customize the name, email, and username for a specific Git repository. This is useful for maintaining different identities across multiple projects without affecting your global Git configuration.


---

**Note**: This configuration only applies to the repository in which the `.git/config` file is modified. Your global Git settings remain unchanged.