# How to update the NAONA website

The NAONA website helps people find free eye tests in Kenya. This guide walks through changing the wording above the county picker, checking it on your computer, and publishing it. You can follow the same steps for other text on the page.

## 1. Get a copy of the website

Do this once per computer. You’ll need a GitHub account with permission to publish changes to the NAONA project. Install [Git](https://git-scm.com/downloads), [Visual Studio Code](https://code.visualstudio.com/download) and [Node.js LTS](https://nodejs.org/en/download) (version 22.12 or newer), then open Visual Studio Code.

1. Open the [NAONA project on GitHub](https://github.com/naona-kenya/landing).
2. Click the green **Code** button, select **HTTPS**, and click the copy icon beside the address. The screenshot shows where to click.

   ![The NAONA project on GitHub with the Code menu open. The copy icon is at the right end of the HTTPS address.](public/readme/Screenshot%20From%202026-12-15%2007-31-06.png)

3. In Visual Studio Code, select **View → Command Palette**. Type `Git: Clone` and select it. *Clone* means download a working copy.
4. Paste the address, press **Enter**, and choose a folder such as **Documents**. When the download finishes, click **Open**. Your project folder is called `landing`.

## 2. Open a preview

1. In Visual Studio Code, select **Terminal → New Terminal**. A panel opens at the bottom where you can type commands.
2. Enter each command below, pressing **Enter** after each one. Wait for the first command to finish. It installs the tools the website needs. The second starts your preview.

   ```sh
   npm ci
   npm run dev
   ```

3. Open the address shown beside **Local** in your browser. It usually looks like `http://localhost:5173`. Keep the terminal running while you edit. Only you see this preview.

## 3. Change the wording

1. In the file list on the left of Visual Studio Code, open [index.html](index.html). This file holds the page text, including the county names and eye-test locations.
2. Press **Ctrl+F** (**Cmd+F** on a Mac) and search for `Find a site near you`. Press **Escape** to close the search box. You’ll see this line in the file.

   ```html
   <span class="en" lang="en">Find a site near you</span>
   ```

3. Select just the words `Find a site near you` and type your new wording. For example, the edited line could read `<span class="en" lang="en">Find an eye test near you</span>`. Keep the tags inside angle brackets as they are. The Kiswahili wording is on the line above. If the meaning changes, update both languages.
4. Save with **Ctrl+S** (**Cmd+S** on a Mac). Switch to the browser preview and check the wording above the county picker. You can keep editing and saving until it reads the way you want.

## 4. Publish the change

1. Click inside the terminal and press **Ctrl+C** to stop the preview. Run the following command to check that the site builds successfully.

   ```sh
   npm run build
   ```

2. If the build reports an error, resolve it before publishing. If it succeeds, click **Source Control** in the left sidebar. Under **Changes**, click `index.html` to review the old and new wording side by side.
3. Hover over `index.html` in the list and click its **+** button. This selects the file for your update. In the message box, write a short description such as `Clarify the county picker wording`, then click **Commit**. A commit saves a named version on your computer.
4. In the terminal, run the command below. *Push* sends your saved version to `main`, the branch Vercel uses to publish the website. If GitHub asks you to sign in, use the account with access to the project.

   ```sh
   git push origin main
   ```

5. Vercel publishes the update automatically after the push. Give it a moment, then refresh the [live NAONA website](https://naona.co.ke) and check the wording in the same place you checked the preview.

## The next time you make a change

Open the same `landing` folder in Visual Studio Code and start a new terminal. Run `git pull` to pick up the team’s latest changes, then `npm run dev` to start your preview. Follow steps 3 and 4 to edit and publish.
