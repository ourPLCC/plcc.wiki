Below describes how to use feature branches to allow a bug to be fixed without prematurely releasing a feature.

# Current

Below is a rough approximation of our current commit history. Circles are commits, ovals are tags, and rectangles are branches. So we have one branch, `master`. We have several tags, one for each release. In this diagram, time flows up.

> **Note:** GitHub makes it easy to download a zip for each tag (for example see <https://github.com/ourPLCC/plcc/tags>). So tagged commits are easy to distribute to non-Git users. Just what you want for each release.

![branch-model](https://plantuml.com/plantuml/svg/LP1B3i8m34JtFeLth5erIJyiK5N15RX0r4O5YRHI4ZW_qLY8PlLYUJBsU8h9XlJsBphnRVV-cIATkQf67cW0U-h1ZZgmfHOqP41D6bIam8QorTskaMBQWrqTVrJTr4rPgdzfQdNiwbAiIx66-FYvK8kN36Gi9TCOYuetOtanPWGILqP8SMG45pl6CNAeQx3R_72HPXiMzZOc5_AnBjNlFRbjoQVy0W00 "branch-model")

`master` points to a commit that is not in a release. It's version, stored in src/VERSION, is `3.1.1-dev.0`. That indicates it is a development copy and may contain changes that have not yet been officially released. When we decide to make a release, we tag `master` with a relesae tag.

> **More details on how a release is created**
>
> To create a release, we create a commit on `master` that has an updated CHANGELOG and an official release number in VERSION, and tag that commit.
>
> Right after re release, we create another commit on `master` that contains a development version in VERSION, making it safe to commit new changes to `master`.


# So far, so good

Each summer, new changes are proposed and added to `master`, and we cut releases as we go. By the end of summer we have a release that we are happy with, and that's the release for the year.

We've never had a severe bug that needed to be fixed immediately. But if we did, the process would be easy. Make new commits to `master` and cut a new patch release. Life is good.

# Something wicked this way comes

Now a potentially disruptive change has been proposed. We don't want to release it immediately because instructors need time to prepare. So what do we do? Easy, add it to `master` and don't cut a release. Tell instructors about the coming change and that they can try it out by cloning our project and checking out `master`.

![branch-model-1](https://plantuml.com/plantuml/svg/JO_F2i8m38VlUOgmYwUEYRW_83BqxiaN26tP1hQL9jlp6pi4B_aI-C8l6LaeonfUSC1x2c4HXW6DkM8FVM47NM4BRU4PL7qayGnHArPkuRo-PTaysfdYv2iaHWSErHw-zfCc1fQKQVAudUfZtVoFZOuxiEJi1fPitRvbYdRME4lPOI0Md_N6Y_dreuzEF_W0 "branch-model-1")

But now, what happens when a bug is found in our currently supported release? If we fix it in master and cut a new release, that release also has the new disruptive change. The diagram below shows the problem (note, the new release is v4.0.0 because it contains a breaking change as well as the bugfix).

![branch-model-2](https://plantuml.com/plantuml/svg/JL1D2y8m3BtdLmGldZOwr7s0oD2x9_z0jjQkO3jfk-7FjsOJTidZ9UIzbxGXae-JVS4URwEr9WOe16RP1Hje66ke6Ike64ie6K-GTkvZL05SghZh9lqqdnrIm6vjIHFyz8vcLjWFvBJYgOGEaq0XG28R9Q47wG0XZfwqmlcG5xdOKh6bHwPB5pdHie2SSXcl1advwidrGqhPavTeAKJbVpUUipzfbPFf1Ly0 "branch-model-2")

The only way for an end user to get the bugfix is to upgrade to the new disruptive release.

# Release branches for the win!

To avoid this, we should fix the bug directly on the release that has the bug. We'll need a place in Git to do this. So we create a release branch. Suppose v3.1.0 contains the bug. Then we create a branch named v3.1 that initially points to the same commit that the v3.1.0 tag points.

![branch-model-3](https://plantuml.com/plantuml/svg/JO_D2eD038JlUOhWfIV5KkeFb2BjlQU-G70N5RghRABFtnWfz9APWIzCqh5GaZLyu8JFEOH965hCypisq9ZMK9jMK9bUGT7NB9uXwiJCJPpMHQRDOpzI77o6nEZ0eTBjJhzfO62P4mqUjqjnBih_M6ey1Atd8D2wTVkHAFQZrlMKdAqVBX2BJthjBV_vUlT6T3uw_UeB "branch-model-3")

We checkout v3.1 and commit a fix. Then we cut a new release v3.1.1.

![branch-model-4](https://plantuml.com/plantuml/svg/LL3B3i8W4BplLsnwyTIcnDX7OaoZTq_-mBOW9H5gW3P-lXHgr0ipiyjiPhTpdgoVzGDsU9cqLjv1Ytb-mWQQY3MmSYDrn0ggY0S8dklaXGCJNiouSdP-UhK874OoKcH83ldMxMTvLwzOwe5Z6D12lm8hrq4taWwSdon9WSk-O4NvAyj_oGe6gOenKJ9WJ9dQtybdIsOOGyg1B8_cn3GvBspOzfX_UDWqYFYb4uQ7ixm1 "branch-model-4")

One last problem. The fix now exists for `v3.1`, but not for `master` and the future release. So we need to either cherry-pick (a git operation) commit 9 to `master`, or merge `v3.1` into `master`. Let's to the latter.

![branch-model-5](https://plantuml.com/plantuml/svg/LL3B3eCW4BplLsoyUD90clf8ciQqzvxw0oWKJGesWAQVNrsqQI_Cp2uxEz3u85oOp1DIl8x63C43vvXbP-HiPpNKX1LKX2Lmjf6Ii822y0YBpMqCoeDTJapauDtq2iEiiEk5rIf1uL5ktNRIZ-5DfHOaqgOMu-hLwIwq1nz69xJ2-P3pdFrAzYzvpY5MaIB50QIOiRrRftXnmdRz4hCJJj9mP4RueDpwxbFs5MmLTATHLYv_zG40 "branch-model-5")

So now commit 10 contains the new change in 8 and the bug fix in 9, but 9 only contains the bug fix.

# What would we do without Git?

Git is allowing us to manage multiple "live" lines of development. This is difficult to do without Git.

---

Licensed under CC-BY-SA 4.0