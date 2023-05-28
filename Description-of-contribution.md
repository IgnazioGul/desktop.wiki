# GitHub Desktop
![obrázok](https://user-images.githubusercontent.com/92673342/236512799-910c52b4-f48e-48da-bfa7-609ec8335278.png)
## Introduction
GitHub Desktop is neat tool in form of multi-platform desktop application. As name indicates, it is mainly dedicated to work with GitHub repositories and work on desktop computer’s environment.
## Project purpose
Its main purpose is to make version control of source code easier via simple and intuitive UI. Motto of the project is: *“Focus on what matters instead of fighting with Git”.*
## Importance
Nowadays, more and more people use programming techniques in their school or work. Source code version control is almost inseparable part of it. This project enables also less experienced users handle this complex functionality in user-friendly manner. So, it can be important and helpful tool for (not only) coding beginners.
## Alive Status
Project can be classified as big and alive project. Its **contribution** **peak** was in year **2017**, but still (to these days) there are new issues regularly opened and resolved. In last month 43 Pull requests were opened and merged by 11 people. Today (3rd of May 2023), there is **759 opened issues**.
![obrázok](https://user-images.githubusercontent.com/92673342/236512915-6fa1395d-b9af-4fe8-bdc1-05b0d8b610a7.png)

## Technologies
Vast majority of source code is written in **TypeScript (93,5%)** and its framework **React**. Second most used language is **Sass (5,6%)**. Other than that, *JavaScript, CSS* and *Shell* are also used. To make application cross-platform, using web technologies but still remain in form desktop app, **Electron** framework is used.

# Issue #1 - Add retry option after failed attempt to delete a repo
*Link to issue: <https://github.com/desktop/desktop/issues/15840>*

## Issue description
When a user attempts to remove a repository from github desktop, they have the option to also remove it from the local disk into the trash. This action can fail, for instance because the repo or one of its files is open in a different application. In case of failure a generic error popup is displayed.

The purpose of this issue is to show a dedicated popup that allows the user to directly retry removing the repo to the trash. For instance they can close the file that blocks the action in a different application. It saves the user the manual clicks to retry the action.

## Requirements
The application already has a workflow for retrying certain actions. The goal is to implement the feature using this workflow. It is also required to create a new popup dialog, because the generic error popup is not longer suitable for this feature.

## Source code files
11 files were changed. Some of them only have minor changes that are needed to make everything work together.

📂 app/src
>📂 lib
>>📄 error-with-metadata.ts
>>
>>📂 stores
>>>📄 app-store.ts
>>>
>📂 models
>>📄 popup.ts
>>
>>📄 retry-actions.ts
>>
>📂 ui
>>📄 app.tsx
>>
>>📂 dispatcher
>>>📄 dispatcher.ts
>>>
>>>📄 error-handlers.ts
>>>
>>📄 index.tsx
>>
>>📂 local-changes-overwritten
>>>📄 local-changes-overwritten-dialog.tsx
>>>
>>📂 remove-repository
>>>📄 index.ts
>>>
>>>📄 remove-repository-retry-dialog.tsx (NEW)


## Design of the fix
The existing workflow of retrying actions in case of a specific error looks like this:
- The specific error is a class that extends the superclass `ErrorWithMetadata`. In the metadata of the error a retry action is specified.
- Retry actions have a enum type `RetryActionType` and some parameters
- In the `error-handlers.ts` there are the implementations of methods that handle the specific error types. The error handlers are registered to the dispatcher
- In the `dispatcher.ts` class it is specified what error handler will be executed for the `RetryActionType`
- Also there are specific types of popups
- In the error handler the popup is called to be shown and the retry action is passed as parameter
- The user can perform the retry action from the popup dialog

For the new feature I followed this workflow. The UML sequence diagram below shows the workflow for this feature.

![CES drawio](https://user-images.githubusercontent.com/30997567/236633874-46debac2-8adc-429c-9b04-bfa7e043ca98.png)

## Fix source code
As stated above 11 files were changed in total. But some changes are only a matter of a few lines of code to make everything work together.
Therefore in this section I will only describe the core changes of this feature.

I created a new Error class `RemoveRepositoryError` that extends the `ErrorWithMetadata` class.

![image](https://user-images.githubusercontent.com/30997567/236523073-af18c8be-57a7-43d3-a19f-66ca717b1622.png)

This error is raised in case the repo could not be removed instead of the generic `Error` class.

![image](https://user-images.githubusercontent.com/30997567/236523385-d79faf6f-5835-4330-9373-9739127168e6.png)


In the metadata of this error I passed the retry action of type `RemoveRepository` I created for this error. It calls the function `removeRepository` in the dispatcher.

![image](https://user-images.githubusercontent.com/30997567/236522107-e030e9f2-9b0b-4239-b740-912195e6c6c9.png)

In the `error-handler.ts` I created a method `removeRepositoryHandler` that handles the `RemoveRepositoryError` when it's raised. The handler shows a newly created popup `RemoveRepositoryRetryDialog` and passes the retry action to it.

![image](https://user-images.githubusercontent.com/30997567/236522376-b9f0cf3e-cf99-43d4-92e3-fa9d05a779fe.png)

In the new popup there is the error description and buttons to either retry the action or cancel.

![image](https://user-images.githubusercontent.com/30997567/236526768-25df2c7b-a91f-4172-89ce-e4f97f7d9a20.png)

The method assigned to the Remove button calls the retry action that is passed to the `RemoveRepositoryRetryDialog`. So, by this the user can trigger the removal of the repo again.

![image](https://user-images.githubusercontent.com/30997567/236522487-996b92df-6442-4d6f-829d-7dfe85e60c87.png)


## Submit of the fix
The fix was submitted as a PR here: https://github.com/desktop/desktop/pull/16647

Current state: **awaiting a review** by a contributor (5<sup>th</sup> May 2023, 18:36).

# Issue #2 - Clone Directory Messes Up When Changing URL 
*Link to issue: <https://github.com/desktop/desktop/issues/15842>*
## Issue description and Requirements
The issue is tracked on GitHub Desktop project issues ([Clone Directory Messes Up When Changing URL · Issue #15842 · desktop/desktop (github.com)](https://github.com/desktop/desktop/issues/15842)) and describes an unexpected behavior of the clone repository section.

This section is made of a popup which accepts as input the URL of the repository and the local clone path on the local disk.

While the clone directory can be defined manually by the user, in the beginning it is auto-generated from the URL of the repository.

The issue states the impossibility of making any manual changes to the URL of the repository (e.g., re-writing it in the input box) without modifying the local clone path, which goes back a folder each time a "`/`" (*slash symbol*) is removed or added on the URL.

Clearly the user should be able to modify the URL on the fly without going back to the root directory of the filesystem.

![obrázok](https://user-images.githubusercontent.com/92673342/236513066-e936d31d-ec4e-4b63-b95d-19c56a862516.png)

## Design of the fix
The remote URL gets parsed and mapped into an object containing three strings: `hostname` (e.g., GitHub, Bitbucket...), `owner` and `name` of the repository.

After the URL gets parsed, the repository name is used as the final directory name of the local clone path.

It can happen that the parsing is made erroneously, and this causes the issue with the local clone path.
For example, given the URL: `https://github.com/someuser/somerepo`, and suppose that the user wants to delete the repository name on the URL in order to clone another repository.
While the user edits the URL on the fly, the URL could be `https://github.com/someuser//`.

The output of the parser, prior to the fix would have been:

`{owner: 'someuser', name: '/', hostname: 'github.com'}`

Since the base clone path is joined with the repository name using `Path.Join(..)`, a path of the type `/Users/xyz/Documents/GitHub/desktop//` would become `/Users/xyz/Documents/GitHub`.

One of the contributors of the project suggested to rewrite the logic of the parser in order that it would stop capturing after encountering a valid name and owner pattern, but also that the logic in the parser is heavily relied upon and hasn't been touched in a long time so that it’s not clear if fixing this issue would be worth the risk.

Since parsing is made with the use of regex to extract the three parts from the URL, we thought that it would certainly be possible to build a regex that extracts the correct information only on a correct URL, otherwise returns NULL.

With a fix of that type, it would be possible to fix a parsing method that is used in many points of the application with the minimum impact on the source code and without twisting the logic of the actual parsing. This also allows to re-use the existing unit test for the regression testing after the code change, however additional test cases have been added in order to cover the invalid URLs taken in consideration in this fix.


## Changes of source code files
The fix was applied to the file `app/src/lib/remote-parsing.ts`, which contains the regex utilized to extract hostname, owner and `repo\_name` from the Git URL.

![obrázok](https://user-images.githubusercontent.com/92673342/236513204-2c42bf22-d737-4807-888a-d64da7a3dfcd.png)

The additional test cases have been added in the file `app/test/unit/remote-parsing-test.ts`:
![image](https://github.com/IgnazioGul/desktop/assets/75915438/6f618086-f540-4c70-b68e-3a150872beaa)

## Pull request
The pull request is available at the following url: [Clone Directory Messes Up When Changing URL by IgnazioGul · Pull Request #16633 · desktop/desktop (github.com)](https://github.com/desktop/desktop/pull/16633).

It describes briefly the issue, the fix and has a POC attached.

Current state: **awaiting a review** by a contributor (3<sup>rd</sup> May 2023, 17:43).


# Issue #3 - Link to editor settings on the tutorial screen
*Link to issue: [https://github.com/desktop/desktop/pull/16638*](https://github.com/desktop/desktop/pull/16638)*
## Issue description and Requirements
**GitHub Desktop** is complex application with broad functionality, so for better orientation within application, **tutorial mode** is initiated in the first run. It should guide user through basic functionality of this tool.

Main object of this issue is **“options” link** located here:
![obrázok](https://user-images.githubusercontent.com/92673342/236513405-fd951687-b92a-4883-ad53-140568a04cc5.png)

As indicated in prior text, it should bring user to settings about *Default Editor.* However, wrong setting tab (`Advanced`) was popped up. Misleading tab:
![obrázok](https://user-images.githubusercontent.com/92673342/236513467-7df1657f-d40e-4b94-a7b0-cc7d48538214.png)

## Changes of source code files
To fix this issue was necessary to alter only one component in `tutorial-panel.tsx` file. It was change of window that should be invocated by the click on button.

![obrázok](https://user-images.githubusercontent.com/92673342/236513600-74cbd844-8b2b-4c34-afac-0a6211a025cf.png)

## Design of the fix
This issue belongs to the category of the easiest ones. Initially we have chosen different issue (more complex), but while we were inspecting code/making research, somebody came with the solution that have been accepted. For time shortage, we decided to go on smaller one.

Solution of this issue doesn’t use any special design or pattern. It is simply changing what instance of **PreferenceTab** should be displayed in popup right after clicking on preference button.
## UML Diagram
Activity diagram that compares action-flows achieving change of **Default Editor** settings before and after fix of this issue.
![obrázok](https://user-images.githubusercontent.com/92673342/236513689-1e4626b5-d192-41cf-8061-a2b6fb30913d.png)


## Pull Request
Pull-request with solution for this issue is available here: <https://github.com/desktop/desktop/pull/16638>

Current state: **merged** (4th of May 2023, 19:34)