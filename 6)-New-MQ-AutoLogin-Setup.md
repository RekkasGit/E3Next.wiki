Follow these instructions after downloading the latest release of MQ + E3Next in order to setup or import your MQ2AutoLogin profiles.

## If you already have an MQ2AutoLogin.ini from a previous install

|Step|Example|
|----|-------|
|1. **Before** starting MQ, copy your MQ2AutoLogin.ini into your `macroquest/config` folder.|![autologinini](https://github.com/RekkasGit/E3Next/assets/100880604/2fb3f4e5-94dd-4427-9ab2-8bda6dde6be7)|
|2. Start MacroQuest.|![startmq](https://github.com/RekkasGit/E3Next/assets/100880604/891ee4f6-80c8-4dba-888a-69a4563e0585)|
|3. The first time starting MQ, you will get a popup to set a master password for autologin. You can if you want, but if you don't want to then be sure to check the `Never ask again` box then click OK. If you just close the window, you will be nagged again in 30 days.|![setuppw](https://github.com/RekkasGit/E3Next/assets/100880604/7b7d78ee-e5e8-4400-a870-4d45a39ab0f4)|
|4. Left click the MQ icon in the task bar to bring up the AutoLogin configuration.|![openautologin](https://github.com/RekkasGit/E3Next/assets/100880604/9be1cbfd-57fb-4781-943f-d514f5f94779)|
|5. Expand autologin and select Profiles.|![profiles](https://github.com/RekkasGit/E3Next/assets/100880604/0d1a9999-edee-4d1e-9eaf-422b021795ca)|
|6. If you see no profiles, select `Settings` from the menu on the left.||
|7. Click on `Load Legacy Config`.|![loadlegacy](https://github.com/RekkasGit/E3Next/assets/100880604/523ad155-81a5-4535-bbe4-1f9f87a3f00a)|
|8. If you still see no profiles, ask in Discord.||
|9. For most normal scenarios, you should now be all set.||

## If you are setting up MQ and MQ2AutoLogin for the first time

|Step|Example|
|----|-------|
|1. Start MacroQuest.|![startmq](https://github.com/RekkasGit/E3Next/assets/100880604/891ee4f6-80c8-4dba-888a-69a4563e0585)|
|2. The first time starting MQ, you will get a popup to set a master password for autologin. You can if you want, but if you don't want to then be sure to check the `Never ask again` box then click OK. If you just close the window, you will be nagged again in 30 days.|![setuppw](https://github.com/RekkasGit/E3Next/assets/100880604/7b7d78ee-e5e8-4400-a870-4d45a39ab0f4)|
|3. Left click the MQ icon in the task bar to bring up the AutoLogin configuration.|![openautologin](https://github.com/RekkasGit/E3Next/assets/100880604/9be1cbfd-57fb-4781-943f-d514f5f94779)|
|4. Expand autologin and select Settings.|![settingsmangaeinstalls](https://github.com/RekkasGit/E3Next/assets/100880604/cd5ee458-2b6d-438e-8495-64d1b32ad569)|
|5. Click `Manage EQ Installs`.||
|6. Select `emu` and click `Edit EQ Install`.|![manageeqinstall](https://github.com/RekkasGit/E3Next/assets/100880604/57a2d7df-eb10-4912-8b33-17248f29a553)|
|7. Click `EQ Path` and then click `Choose`.|![editeqpath](https://github.com/RekkasGit/E3Next/assets/100880604/bad16dcd-be3f-4348-97c2-730b06dc9644)|
|8. Set the path to your EQ install directory.|![choosepath](https://github.com/RekkasGit/E3Next/assets/100880604/4a0d9f56-2110-4cab-bc32-5abec4bc2200)|
|9. Click ok/save until the menus all close.||
|10. Right click the MQ icon in the task bar and select `Launch without Login`.|![launchwithoutlogin](https://github.com/RekkasGit/E3Next/assets/100880604/57de5fa2-3d87-485b-a6ea-27c84986d486)|
|11. Go through manually logging in one of your accounts.||
|12. As you login, you should see that MQ2AutoLogin automatically populates with the characters from that account.||
|13. Once you have characters, you can begin adding them into profile groups.||

## Tips

- From the MQ tray icon right click menu, you can enable or disable characters in a profile group using ctrl + left click.
- Set hotkeys on profiles by right clicking a character in a profile group and editing their profile.

## Troubleshooting

- If you have an MQ2AutoLogin.ini but are seeing no characters/profiles, try going to `Settings` and clicking `Load Legacy Config`.
- If you are getting popups stating no eqgame.exe can be found, go to `Settings` and click `Manage EQ Installs` and make sure the `emu` install has a valid path to your EQ folder.
- If you try to launch EQ through autologin and nothing happens, this may also mean your EQ install path is set incorrectly. Follow same steps as above.
- If you've been using autologin for 30 days and are suddenly being asked to enter your master password again, then you probably didn't click `Never ask again` when first setting up MQ on the master password prompt. Go to `Settings` and click `Retrieve master password`.
![retrievemasterpw](https://github.com/RekkasGit/E3Next/assets/100880604/0fefc524-2c73-44e1-9ff9-fc3bd64e2cfe)
- If you're wondering where MQ2AutoLogin.ini went, it has been replaced with an sqlite3 database which you can find in your config folder called `login.db`. It shouldn't be necessary to look at this, but if you wanted to, then you can use something like DB Browser for SQLite.