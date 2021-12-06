This section provides some basic rules when submitting and reviewing Merge Requests(MRs).

[[_TOC_]]

# Why MRs?

MRs are a great way of sharing information and can help us be aware of the changes that are occurring in our codebase. They are also an excellent way of getting peer review on the work that we do, without the cost of working in direct pairs.

The primary reason we use MRs is to ensure quality in the commits that are made to our code repositories, which are also in line with our [style guide](https://gitlab.com/kahuna-workforce-solutions/kahuna-ui-2.0/-/wikis/Guidelines/Style-Guide).

# Preparing an MR (reviewee)

![ezgif.com-gif-maker](uploads/c967bb884aa0e436e3947abefa1e644c/ezgif.com-gif-maker.gif)

We want to make our merge requests easier for reviewers so that code can ship quickly and empty the review column. This starts even before coding, [Planning of tasks](https://gitlab.com/kahuna-workforce-solutions/kahuna-ui-2.0/-/wikis/Guidelines/Breaking-Down-Stories)

## Make smaller pull requests
 Making smaller pull requests is the #1 way to speed up review time. Because they are so small, it’s easier for the reviewers to understand the context and reason with the logic.

It’s easy to make big pull requests. It’s difficult to make small, logical ones that are quick to review, push, and achieve velocity with.  

## Write useful descriptions and titles
Writing a useful description in the “details” section of your pull request. The most helpful descriptions guide the reviewer through the code as much as possible, highlighting related files and grouping them into concepts or problems that are being solved. If it is a new feature, add a link to the ticket that describes the user story and briefly touch on the technical implications of the changes you made. If you are fixing a bug then detail why the bug was happening in the first place and what you have done to fix it.

Ensure that your MR title is scannable. People will read through the list of MRs attached to a repo and must be able to distinguish between them based on the title. Include a **type**, **story/issue** reference if possible, so the reviewer can get any extra context. Example
- feat/ANG-123/task description
- bugfix/ANG-321/fix description

## Make it visual
Add some screenshots for your front-end changes! Screenshots simply make the job for the reviewer much easier. It’s easier to reason about front-end changes when you can visually see what’s been changed in the pull request. If you’re feeling extra generous, add a GIF or video of you using the feature.


A good quality MR will have the following characteristics:
* It will be a complete piece of work that adds value in some way.
* It will have a title that reflects the work within, and a summary that helps to understand the context of the change.
* There will be well-written commit messages, with well-crafted commits that tell the story of the development of this work.
* Ideally it will be small and easy to understand. Single commit MRs are usually easy to submit, review, and merge.
* Be explicit about what feedback you want, if any: a quick pair of :eyes: on the code, discussion on the technical approach, critique on design, a review of copy.
* Be explicit about when you want feedback, if the MR is work in progress, say so. A prefix of “[WIP]” in the title is the preferred pattern to indicate that state.


# The Reviewer
![giphy__1_](uploads/0cef56de6220ed058033798578e62c41/giphy__1_.gif)

- Read the pull request title and body to see that you get the need and value of the pull quickly.
- Check the ticket(ANG-123) hopefully linked 
- Validate sane git commits.
- Validate CI checks are passing.

## Approve / Block / Comment
### Commenting
Whilst it might be very polite only to comment and not blocking/approving, you need to take a stand, especially as the main reviewer.

### Blocking
You SHOULD block the pull request if there’s anything that’s a blocker in your opinion.
State what is the blocker explicitly.

Once all is approved for merging it is usually the **reviewees** responsibility to do all checks and make sure the merge order is maintained. One way to ensure this is using gitlab's 'Merge request dependencies'. If everything looks good merge away

![giphy-tumblr](uploads/4fa7e78a4fe41332c0ee2ec5ce25371e/giphy-tumblr.gif)

