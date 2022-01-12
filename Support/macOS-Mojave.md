**Mojave GM Support**

So far the only issue that seems to have come up is with FDE enablement. We are working to investigate it as it isn't something that we ran into with the betas.

We will update everyone as we discover the root cause.

That said, the MDM story for enabling FV seems to be much better on 10.14.

**Reporting Issues**

If you are testing on 10.14 and run into any issues, please file an issue with us. If it is an Apple issue where an update breaks an existing install, please file a Radar with Apple as well. 

**Filing Apple Bugs**

Please file a Radar at [bugreporter.apple.com](https://bugreporter.apple.com). In order to do so effectively please take the following steps.

1. Install NoMAD Login AD on your 10.14 Mac.
2. SSH into the Mac and run `log stream --debug`
3. Sign out of the console session on the test Mac.
4. Watch the log stream and and look for any NoLo, SecurityServer, or AuthentiationAgent failures. Copy that section of the log to a file.
5. Take a `sysdiagnose` on the trouble system either by running the command or the key-chord of `Control-Option-Command-Shift-Period`
6. Run the `resetDB.bash` script to restore your AuthorizationDB and the default login window will reload.
7. Login and look in `/tmp` for the `sysdiagnose` archive if the window doesn't open on it's own in 5 or 6 minutes.
8. File a bug with your focused log snippet and attach the sysdiagnose archive.
9. There is no step 9!

### Thanks for testing and for filing on the project's behalf!