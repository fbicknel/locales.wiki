# locales

The README file has most of what you need to know to get started. It waffles a bit when it comes to what you might need to do if someone changes the original `en_US` file. By this, I mean that the distribution you are using has a file that differs from the one that is pointed to by the _Sysnew_ tag.

## A better system
What's more than likely needed here is another _branch_, not just a tag. The branch should have the original versions of `en_US` as they appear in the Ubuntu distributions. If you followed this hypothetical branch, you'd see the diffs between those files pretty easily.

From that branch, the patches to make them 24-hour friendly would be very straightforward. Tags on the branch could then point to the particular Ubuntu version for reference.
