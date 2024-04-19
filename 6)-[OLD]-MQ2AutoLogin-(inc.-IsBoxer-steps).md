# Steps for setting up MQ2AutoLogin inside the MQ2 UI.

> NOTE: This MQ2AutoLogin setup is outdated. Find new instructions [here](https://github.com/RekkasGit/E3Next/wiki/MQ-AutoLogin-Setup).  

****Right click on images and open in a new tab to see a larger version.****
<table>
  <tr>
    <th>Step</th>
    <th>Picture</th>
  </tr>
<tr>
    <td>0. Edit your eqhosts.txt in your EQ directory to .
<br/>[LoginServer]
Host=login.projecteq.net:5999
</td>
    <td><img src="https://user-images.githubusercontent.com/4657161/210896644-58ddd352-e2a7-42d6-b622-d0dd7353d720.png"></td>
  </tr>
  <tr>
    <td>1. Right click on the MQ2 system tray icon and make sure AutoLogin is set to enabled. Click to enable if it's not already enabled.</td>
    <td><img src="https://user-images.githubusercontent.com/79019150/201558782-0e523d1b-6c9a-4f59-8e22-5332324ea711.png"></td>
  </tr>
  <tr>
    <td>2. Hover over Profiles and select create new...</td>
    <td><img src="https://user-images.githubusercontent.com/79019150/201559078-10a06935-726e-493f-8847-4f285e66322b.png"></td>
  </tr>
  <tr>
    <td>3. Enter the correct information for your account and hit save. Note: Think of "Profile Set" as your group. Make sure all of the characters you want to auto login at the same time have the same profile set.</td>
    <td><img src="https://user-images.githubusercontent.com/79019150/201559523-1b822dfa-a32b-47b8-8f61-90eaf05369a7.png"></td>
  </tr>
  <tr>
    <td>4. Repeat step 3 for each group member. </td>
    <td><img src="https://user-images.githubusercontent.com/79019150/201559523-1b822dfa-a32b-47b8-8f61-90eaf05369a7.png"></td>
  </tr>
  <tr>
    <td>5. Now when you hover over the Profile Set you should see all of your characters. Note: You can add more than 6 to a profile set and then toggle off or on individual characters by checking or unchecking them as seen here. (Right click to select or unselect.)</td>
    <td><img src="https://user-images.githubusercontent.com/79019150/201560615-28203bd7-b25d-4f7b-917c-2dd92b61642c.png"></td>
  </tr>
  <tr>
    <td>6. If you're NOT using IsBoxer you can now start MQ2AutoLogin by selecting Load All. If you are using IsBoxer--continue to the IsBoxer setup steps below.)</td>
    <td><img src="https://user-images.githubusercontent.com/79019150/201561675-66b7f229-2dbf-49b8-8f2c-fd6b3a4aa205.png"></td>
  </tr>
</table>

# IsBoxer Setup Steps
**This assumes you already have IsBoxer characters, screen positioning, etc. all defined. If we need additional steps for setting that up I can add them later.**
<table>
  <tr>
    <th>Step</th>
    <th>Picture</th>
  </tr>
  <tr>
    <td>1. Right click on the IsBoxer Toolkit system tray icon and select Configuration</td>
    <td><img src="https://user-images.githubusercontent.com/79019150/201562130-a91463b3-6790-4a29-b3e0-08947f03167c.png"></td>
  </tr>
  <tr>
    <td>2. Select the Game Configuration tab and then click on New Profile</td>
    <td><img src="https://user-images.githubusercontent.com/79019150/201562680-680c94c2-4649-49cf-a77d-e112d3cd8f96.png"></td>
  </tr>
  <tr>
    <td>3. You will need to fill out the character name at the top, the main executable filename, the main executable parameters, and the main executable path. The format for this is: <b>patchme "/login:profile set name_server short name:character name"</b> I've provided an example picture. The profile set name must match the profile set name we made in step 3 of configuring MQ2AutoLogin.</td>
    <td><img src="https://user-images.githubusercontent.com/79019150/201562680-680c94c2-4649-49cf-a77d-e112d3cd8f96.png"></td>
  </tr>
  <tr>
    <td>4. Assuming you've already setup character sets in IsBoxer, you can now launch that character set by right clicking on the IsBoxer Toolkit system tray icon, hovering over IsBoxer character sets, and selecting a set that has characters setup both in IsBoxer and MQ2AutoLogin.</td>
    <td><img src="https://user-images.githubusercontent.com/79019150/201564367-74b7f7c2-c6dd-4f52-9e81-58634ae801b4.png"></td>
  </tr>
</table>