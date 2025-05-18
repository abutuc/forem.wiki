After tackling and implementing the 3 issues from the **forem** open-source project we will highlight in this page some difficulties we faced as well as rate the quality level of knowledge artifacts using a 6-scaled rating from A to F.

### Main difficulties faced
* Finding issues to implement and get them assigned to us.
    * Many open issues that were hard to replicate and were not properly label (indicating if anyone could pick them up or not);
    * After finding a suitable issue, when attempting to get it assigned to us we had very low feedback or even 0 responses from the forem team.
* Lack of technical expertise made code understandability difficult.
    * Since we picked a Ruby-on-rails app with no previous experience with the stack, we had difficulty in navigating the code and understanding what was happening behind the scenes due to the **Autoloading** and **Convention over Configuration** features that consumed the information from the Gemfile.
* Not very clear nor organized installation documentation.
    * The project has three different installation guides, one for Windows, one for MacOS and one containerized. The Windows and MacOS had missing instructions that led to a time-consuming installation process.
    * The docker containerized installation works well, but it should be the go-to guide in the documentation, meaning that is should be given a special highlight before the MacOS and Windows ones, since they first suggest you to follow the guide of your OS.


### Knowledge Artifacts Rating

#### Source code - C
In terms of the source code knowledge artifacts, forem:
* Lacks code comments (there are little to no comments);
* Has a lot of technical debt related to the frontend [(mentioned on the documentation)](https://developers.forem.com/technical-overview/architecture#worst-technical-debt);
* Has a lot of tests (although the coverage is not clear)
* Has a good organization of files and follows standard practices of Ruby-on-rails apps.

These reasons, made us rate forem with a "C" for this knowledge artifact. To make the contribution a more pleasant experience, the main improvement would be on adding commented code or, as an alternative, have a documentation that states the technical design decisions to provide the contributor with more confidence on changing the code.

#### Documentation - B
In terms of the documentation knowledge artifacts, forem:
* Has a detailed README
* Has a [Contributing Guide](https://developers.forem.com/contributing-guide/forem)
* Has a [Code of Conduct](https://github.com/forem/forem/blob/main/CODE_OF_CONDUCT.md)
* Has an extensive and clean [Developer Documentation](https://developers.forem.com/)

Overall, forem has a very good documentation structure; however, many pages are lacking information and are even outdated, such as the Installation guides, which can make the project not very pleasant to contribute for first-time contributors. Having this in mind, we rated forem with a "B" for their documentation.

#### Community Support - D
In terms of the community support knowledge artifacts, forem:
* Tracks its issues on the [GitHub Issues tracker](https://github.com/forem/forem/issues), however the tracker has stale issues from 2019, most of the issues are not properly labelled, there is no clear bug validation and replication process to filter and organize the issues.
* Has a good pull request template structure; however, pull request feedback can take up to more than one month and there are many stale unresolved pull requests. 
* Does not have any additional communication channels besides GitHub and appears to have a small number of internal team active contributors which ultimately hinders the community feel and welcoming of new contributors.

The reasons listed above and the overall feeling of lack of communication and feedback we felt during the project, we rated forem a "D" for their community support. 

We think that the leaders of the project should invest on a small support team (1-2 members) that would weekly manage the issue tracker as well as the open pull requests, since currently it seems that they only have two active members that besides contributing weekly to the project, are also responsible for reviewing the open issues and pull requests. Although, it might seem an irrelevant investment, this topic of community support is by far the one that demotivates new contributors to keep contributing to the project (since they do not see their efforts be acknowledged in a timely manner).

#### Roadmap - F
In terms of the project roadmap, forem only has a project board pertaining a hackathon event from 2023, lacking therefore on the transparency regarding the project vision and the priorities, which ultimately can be considered "motivation fuel" for new contributors.
Due to the lack of the component, we decided to rate this knowledge artifact an "F".


### Final Thoughts
In conclusion, it is clear that forem still has a long way to go in order to become an attractive open-source project for first-time contributors and to be able to retain frequent contributors; however, since they still seem to be on a transition from a private project ([dev.to](https://dev.to/)) to an open-source one (forem), it is normal that they do not currently have the proper foundations to build a tight community, but we are sure they will get there eventually.
