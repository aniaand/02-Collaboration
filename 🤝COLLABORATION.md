<h1>🤝COLLABORATION</h1>

<h2>By Frida and Anna</h2>

<h3>Anna and Frida</h3>

Clean Code Project


## 1. Pair Coding in Zed

Zed is a lightweight alternative to PyCharm. Several editors let two people work on the same code at the same time. We’ll use Zed for this lab because its collaboration tools are free and it’s quick to open a folder and invite a partner.

While for large projects, PyCharm and JetBrains IDEs are hard to match, especially when you need to trace a bug or refactor code across many files, Zed is handy for quick AI-assisted coding.

[//]: # (#### EXERCISE #########################################################)


<div class="exercise box">

### 🧑‍💻 Lab Exercise 🤝1: Pair Coding in Zed

1. Download and install Zed from [https://zed.dev](https://zed.dev/). 
2. Open the Collab panel.
3. Sign in with GitHub.

Please pair up with your group in Zed and then...

   - Colleague #1: 
     - Generate some code in a subdirectory of the `02-Collaboration` folder.
     - Ask AI to initialize a Git repository in it.
     - Commit your code to Git.
     
   - Colleague #2: 
     - Ask AI to generate tests for the code Colleague #1 created.
     - Let AI commit your changes.

_There is no output expected for this exercise._

</div>


[//]: # (----------------------------------------------------------------------)

## 2. Sharing Code with Git Remotes

Git keeps a history of your project on your computer. Each commit records a version, so you can see what changed, who made the change, and return to an earlier version if you need to.

A **remote** is another copy of the repository, such as the one your pair creates on GitLab or GitHub. When you **push**, you send your commits to the remote. When your partner **pulls**, they bring those changes into their own copy. Each of you can work on your own computer while contributing to the same project history.

[//]: # (#### EXERCISE #########################################################)

<div class="exercise box">

### 🧑‍💻 Lab Exercise 🤝2: Collaborate on GitLab or GitHub with AI

Please work in pairs, each on your own computer.)

1. **Colleague #1:** Create some simple code using AI or use the code from Exercise 1. Then ask AI to create a GitLab (recommended) or GitHub repository, commit your change, and push the project. Give Colleague #2 write access using their username:

   - **GitLab:** Open the project and select **Manage → Members → Invite members**. Enter Colleague #2’s GitLab username, choose **Developer**, and click **Invite**.
   - **GitHub (personal repository):** Open **Settings → Collaborators → Add people**. Select Colleague #2’s GitHub username and confirm the invitation. Colleague #2 must accept it.

2. **Colleague #2:** After you are added as a project member, ask your AI to clone the repository onto your computer. Add a test for the new feature, run it, and ask AI to commit and push your change.

3. **Colleague #1:** Ask your assistant to pull Colleague #2’s change. Open the repository on GitLab or GitHub and confirm that it contains the feature, the test, and a commit from each person.

4. Review the project history in PyCharm and GitLab/GitHub to examine individual commits, what changes, and see who made each change. (Although the exercise is complete, you can ask AI to restore your code to any point in its history.) 

<div class="student-entry">

Paste the link to your shared repository here. Make sure it is public, so I can open it.



</div><br>

👆**Important**: a link is only half of the work; an up-to-date copy of the repository should also be present in your upload. Please ensure that the latest version of your repository has been `pulled` into the current folder in its subfolder, under `02-Collaboration`.



<div class="info box">

### ℹ️ Had to Work Alone?

If you worked alone, you are still expected to provide your repository link and latest code, and complete Step 2 yourself: add a test for the new feature, run it, and ask AI to commit and push the change. The key point is that this change should be a separate commit and be synced in your local copy of the code and the remote copy on GitLab/GitHub.

</div>

<br>


</div>

[//]: # (----------------------------------------------------------------------)

<h1>APPENDIX</h1>

[Notebook Style 25.2]

<style>


    :root {
        --lineHeight: 20px;
        --max-width: 510px;
    }

    img {
        border-radius: 6px;
    }

    /* ----- VARIOUS BOXES -------------------------------------------------- */


    .box {
        margin-top: 15px;
        padding: 5px 20px 5px 20px;
        border-width: 1.5px;
        border-style: solid;
        border-radius: 6px;
        line-height: var(--lineHeight);
        max-width: var(--max-width);
    }

    /* Placeholders are for instructions such as `Enter your answer here' */
    .placeholder, .answer-container {  /* gray, dashed*/
        max-width: var(--max-width);
        color: rgb(130, 130, 130);
        padding: 16px 10px;
        border: 1px dashed rgb(130, 130, 130);
        border-radius: 6px;
        font-family: "Courier New", Courier, monospace;
        line-height: var(--lineHeight);
    }

    /* Code placeholders are pre-filled */
    .placeholder-code {  /* gray, dashed*/
        max-width: var(--max-width);
        color: rgb(130, 130, 130);
        padding: 16px 10px;
        border: 1px dashed rgb(130, 130, 130);
        border-radius: 6px;
        font-family: "Courier New", Courier, monospace;
        line-height: var(--lineHeight);
    }
    .placeholder-code::before {
        content: "Please write your code within this box, replacing this text."
    }

    .exercise {  /* green */
        background-color: rgb(225, 241, 223);
        border-color: rgba(91, 116, 127, 0.25);
    }

   .exercise * {
      color: rgb(91, 127, 116);
   }

    .student-entry {
        max-width: var(--max-width);
        padding: 16px 10px;
        border: 1px solid;
        border-radius: 6px;
        line-height: var(--lineHeight);

    }

   .exercise > .student-entry, .exercise > * > li > .student-entry {
        background-color: rgb(205, 221, 203);
        border-color: rgba(91, 116, 127, 0.25);
   }

    .info {  /* blue */
        background-color: rgb(210, 234, 244);
        border-color: rgba(91, 116, 127, 0.25);
    }
       .info * {
        color: rgb(91, 116, 127);
    }

    
    .assignment {  /* yellow */
        background-color: #FBE3BB;
        border-color: #EBDDBF;
    }
   .assignment * {
       color: #AF704D;
   }

    .assignment > .student-entry, .assignment > * > li > .student-entry {
        background-color: rgba( 150, 0, 0, 0.1);
        border-color: #AF704D;
    }

    .warning {  /* red */
        color: rgb(139, 83, 88);
        background-color: rgb(238, 213, 217);
        border-color: rgba(139, 83, 88, 0.25);
    }


    .addendum {
        background-color: DarkSalmon;
        color: White;
        font-size: 20px;
        font-weight: bold;
        height: 60px;
        padding-left: 20px;  
        padding-top: 55px !important;      
    }


    .todo {
        background-color: GoldenRod;
        color: DarkRed;
        font-size: 30px;
        font-weight: bold;
        padding-left: 20px;
        padding-bottom: 55px !important;      
        padding-top: 55px !important;      
    }

    .todo-next-year {
        background-color: Gray;
        color: Black;
        font-size: 30px;
        font-weight: bold;
        padding-bottom: 27px !important;      
        padding-left: 20px;  
        padding-top: 27px !important;      
    }
   
    .todo-description {
        font-size:12pt; 
        font-weight: normal;
    }


    /* Code fences */
    pre code {
    
    }

    /* Code block */
    .code {
        color: rgb(18, 18, 18);
        background-color: rgba(250, 250, 250, 0.75); /* gray background */
        border: 1px solid #ddd;
        border-radius: 4px;
        font-family: "Courier New", Courier, monospace;
        white-space: pre-wrap; /* Instead of using break tags for every individual line break, you can simply use newline characters. (However, for double line breaks, a break tag is still necessary, although a single one would suffice.) */
    }

    .codebox {
        padding-top: 0px;
        padding-bottom: 20px;
        padding-left: 15px;
        padding-right: 15px;
        color: rgb(18, 18, 18);
        background-color: rgba(250, 250, 250, 0.75); /* gray background */
        border: 1px solid #ddd;
        border-radius: 4px;
        font-family: "Courier New", Courier, monospace;
        white-space: pre-wrap; /* Instead of using break tags for every individual line break, you can simply use newline characters. (However, for double line breaks, a break tag is still necessary, although a single one would suffice.) */
    }



    details > div {
        padding-left: 15px;
        background-color: rgba(0, 0, 0, 0.05);
        padding: 15px;
        border-radius: 6px;
    }

    details > summary {
        cursor: pointer;
    }

    .quote {
        background: rgba(203, 195, 227);
        padding: 0.8em 10px;
        font-size: 1.05em;
        /*font-style: italic;*/
        line-height: 1.5em;
        color: rgb(123, 115, 147);
        border: 0 solid rgba(203, 195, 227, 0.8);  /* Width is overwritten via border-with */
        border-width: 1.5px 1.5px 1.5px 10px;
        border-radius: 4px;
        color: rgb(108, 60, 128);
        max-width: 500px;

    }

    .quote:before {
        content: "\“";
        font-size: 4em;
        line-height: 0.1em;
        margin-right: 0.25em;
        vertical-align: -0.4em;
        color: rgb(183, 175, 207);
    }

    .quote p {
        display: inline; 
    }


    .author {
        margin-top: 0.5em;
        color: rgb(123, 115, 147);
        font-style: normal;
        font-size: 0.8em;
    }


    /* ----- TEXT ----------------------------------------------------------- */


    p, li, h1, h2, h3, h4, h5, h6, pre {
        max-width: var(--max-width);
        line-height: 1.25em;
    }

    .rule-code{
        color:lightgray;
        font-size:11pt;
    }

   /* Horizontal rules */
   hr {
    border-color: lightslategrey;
    border-style: dashed;
    border-width: 0.5px; 
   }

    
   /* List items */
    li {
        margin-top: 0.75em;  /* distance between list items */  
    }

    
    /* ----- TABLE -----------------------------------------------------------*/

    table {
        border-collapse: collapse;
        width: 100%;
    }

    th, td {
        border: 1px solid #000;
        padding: 8px;
        text-align: left;
    }

    .clean-code {
        color: OliveDrab;
    }

    .dirty-code {
        color: IndianRed;
    }

</style>
