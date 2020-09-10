Currently, testing your local skill project is only available to Amazon accounts in the North America region. However, developer accounts in other regions may still use this feature by completing the steps below. 

> **NOTE:** This guide assumes you are using the [Alexa Skills Toolkit for VS Code](https://developer.amazon.com/en-US/docs/alexa/ask-toolkit/get-started-with-the-ask-toolkit-for-visual-studio-code.html) and have a local skill project on your local machine.

### 1) Create a new US-based Amazon Developer account

1. Go to [https://developer.amazon.com](https://developer.amazon.com/).
2. Click **Sign In** in the upper-right corner.
3. Click **Create your Amazon Developer account**.
4. Complete the requested fields for your name, email, and password, and then click **Create your Amazon Developer account**. Follow the guided steps to create your account. When you reach the developer registration page, ensure that **Country/Region** for the new account is set to **United States**.
<img width="700" alt="Screen Shot 2020-07-21 at 5 12 52 PM" src="https://user-images.githubusercontent.com/627279/88130226-d0f91200-cb8e-11ea-9276-c919a913c243.png">

### 2) Link your new US-based account to your existing Amazon developer account

1. Sign in to the [Developer Portal](https://developer.amazon.com) using your non-US Amazon developer account.
2. Go to **Settings > User Permissions**.
3. Click **Add New**.
4. Enter the email of your US-based account’s and select **Administrator** as its role. Click **Save**.
5. The Developer Console will send an email invitation to your US-based account’s email. The email comes from `mas-deveportal-contactus@amazon.com` and is titled "Amazon Developer Program Invitation from [Your Developer Name]". Click the link in the email to sign in to the Developer Portal and approve the invitation.

### 3) Sign in to US-based account from Alexa Skills Toolkit

1. From Alexa Skills Toolkit, sign in to your US-based account using the **Profile Manager**, which can be found as a context menu in the Skills Management pane.

    <img width="400" alt="Screen Shot 2020-07-21 at 6 48 05 PM" src="https://user-images.githubusercontent.com/627279/88146558-e41cd980-cbb0-11ea-934e-4748a24858bd.png">
2. Enter a **profile name** (which will be used later) for your US-based account and click **Create**. This will open the Amazon Developer login page.
3. Sign in to your US-based Amazon Developer account and approve the requested permissions for the extension.

### 4) Configure your skill for new US-based account

1. Ensure your active ASK profile in Alexa Skills Toolkit is set to your US-based account profile. This can be configured at any time in the bottom status bar of VS Code in **ASK Profile**.
2. Open a local skill project which you plan to use for local debugging by clicking **Open local skill** under the Skills Management pane.
3. Open the skill projects’s `ask-resources.json` file and update the profile name of your skill to the **profile name** of your US-based Amazon profile created previously:
    ```jsonc
    {
      "askToolkitResourcesVersion": "2020-04-15",
      "profiles": {
        "USAccountProfileName": { // Previously, NonUSAccountProfileName
          "skillId": "amzn1.ask.skill.abcdef12345", // REQUIRED
          "skillInfrastructure": {
            "type": "@ask-cli/hosted-skill-deployer"
          }
        }
      }
    }
    ```
4. Ensure the `skillId` attribute is also present in the configuration above. This is required for the local debugging process to start.
5. From the sidebar, select **Test skill** to open the Alexa simulator in your browser. Ensure your are signed into your **US-based developer account** and then enable testing for your skill in **Development** from the dropdown.

To proceed with testing your skill, please follow the steps outlined in the [Test your local Alexa skill guide](https://developer.amazon.com/en-US/docs/alexa/ask-toolkit/vs-code-ask-skills.html#test).
