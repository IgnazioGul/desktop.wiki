# Issue #1 - Add retry option after failed attempt to delete a repo

This issue was a request to implement a new feature. The description is short and straightforward. The implementation, on the other hand, turned out to go deeper than it seemed. It was necessary to understand the existing workflow for retry actions and follow it. There was no documentation available that described this particular workflow. Thus, the challenge was to understand the process only by the source code and extend it with the new feature. The code has short comments that are helpful to a certain degree, but not entirely consequent and thorough. Regarding the community support, I got quick replies. I had some interchange with developers that advised me against taking issues, I expressed my interest on. Finally, I found this issue, that was suitable. However, my pull request was not yet accepted. It seems that I opened it in a point of time, where the team is short on resources, because the stack of open PRs grew to 17 in the last weeks.

| Category          | Score  | Notes  |
|-------------------|:--:|---|
| Documentation     | **F**  | not available for my feature  |
| Issue Description | **B**  | solution could have been described more detailed  |
| Source Code       | **B**  | clean code, but sometimes lacks of descriptive comments  |
| Community Support | **B**  | quick replies and recommendations, but PR not yet reviewed  |

# Issue #2 - Clone Directory Messes Up When Changing URL
This issue presented a bug on the validation of a string, in a concise and accurate way with all the steps to reproduce the bug. 
It was not easy to locate the affected source code so as to analyze the behaviour, so to smooth over this problem it was decided to use devtools extension to debug the application. 
The installation of the extension has been onerous since the technologies involved are not officially compatible with the devtools and it demanded much more labour then normal.
However, after the complete setup of the work environment, the solution was very straightforward and involved a regular expression, which was more strict after the fix and only allowed well formed values.
Understanding the affected code was not difficult at all, the code itself is very clean and well destructured with different tests that helped me to check that no regression was introduced, however beside only few comments, there was not documentation about this feature.
The community and the contibutors seems to be undersized for the the size of the project, there are many uncommented PRs and mine took almost 2 weeks to get a review, in which it was asked me to add some test cases to cover and check the invalid formats rejection.
| Category          | Score  | Notes  |
|-------------------|:--:|---|
| Documentation     | **D** |  Some comment is present in the code but there is no more documentation |
| Issue Description | **A** |  Concise and accurate way with all the steps to reproduce the bug |
| Source Code       | **A** |  Understandable and clean  |
| Community Support | **E** |  Slow answers and reviews because of the undersized team |

# Issue #3 - Link to editor settings on the tutorial screen
This issue demanded only small effort to actually fix it. The hardest part about whole contribution was to run project on local machine. Setting it up took lot of time and many 3rd party installations were needed. Afterwards, to properly debug the code, another (non-trivial) changes had to be done. After all this labour, following manual in the issue was cherry-on-top. Issue was well-descripted and easy to understand, so it helped a lot.

In the end, community appreciated value of this fix, so they have decided to approve and then merge our Pull Request. 

**Conclusion**: Easy issue, that contributed to better user experience and was accepted by maintainers of the product.
| Category          | Score  | Notes  |
|-------------------|:--:|---|
| Documentation     | **F** | Nothing was added to documentation.  |
| Issue Description | **A** | Author of the issue provided highly understandable description also with manual to fix it. |
| Source Code       | **A** | For this small change, it was easy to identify which area has to be edited and how. |
| Community Support | **A** | Community admitted meaning of this fix and decided to approve and merge PR. |
