When you're ready to commit, be sure to write a Good Commit Message™.
What's in a Good Commit Message™?

We follow most [general engineering best practices from other projects](#how-others-do-it) using Git. Some additional guidelines specific to CockroachDB apply.

**tl'dr:**
- General best practices:
  - (must) Keep in mind who reads: think of the reviewer, think of the release notes
  - (must) [Separate subject from body with a blank line](#commit-title)
  - (must) [Use the body to explain *what* and *why* vs. *how*](#commit-description)
  - (recommended) [Keep the commit title concise but information-rich](#commit-title)
  - (recommended) [Use the imperative mood in the subject line](#commit-title)
  - (recommended) [Wrap the body at a consistent width under 100 characters](#commit-description)
  - (suggested) [Do not end the subject line with a period](#commit-title)
- Specific to CockroachDB:
  - (must) [Include a release note annotation](#release-notes), in the right position
  - (recommended) [Prefix the subject line with the affected package/area](#commit-title)

Table of contents:
- [How others do it](#how-others-do-it)
- [General structure of a commit message](#general-structure-of-a-commit-message)
- [Commit title](#commit-title)
  - [CockroachDB-specific guidelines](#cockroachdb-specific-guidelines)
- [Commit description](#commit-description)
  - [How to write a good commit description](#how-to-write-a-good-commit-description)
  - [Pay attention to](#pay-attention-to)
  - [CockroachDB-specific guidelines](#cockroachdb-specific-guidelines-1)
- [Release notes](#release-notes)

# How others do it

- [OpenStack](https://wiki.openstack.org/wiki/GitCommitMessages)
- [Erlang OTP](https://github.com/erlang/otp/wiki/Writing-good-commit-messages)
- [MediaWiki's Commit message guidelines](https://www.mediawiki.org/wiki/Gerrit/Commit_message_guidelines)
- [Peter Hutterer, working on XInput](http://who-t.blogspot.nl/2009/12/on-commit-messages.html)
- [Chris Beams's How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)
- [Tim Pope's A Note About Git Commit Messages](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)


# General structure of a commit message

```
docs: summarize changes in title, but be specific

More detailed explanatory text, if necessary. In many contexts,
the first line is treated as the subject of the commit and the
rest of the text as the body. The blank line separating the summary
from the body is critical (unless you omit the body entirely);
various tools like `log`, `shortlog` and `rebase` can get confused
if you run the two together.

Wrap the body to a fixed width consistent with the rest of the
git history.

Explain the problem that this commit is solving. Focus on why you
are making this change as opposed to how (the code explains that).
Are there side effects or other unintuitive consequences of this
change? Here's the place to explain them.

Further paragraphs come after blank lines.

 - Bullet points are okay, too
 - Typically a hyphen or asterisk is used for the bullet, preceded
   by a single space, with blank lines in between, but conventions
   vary here

If you use an issue tracker, put references to them at the bottom
of the explanatory text, like this:

Resolves: #123
See also: #456, #789

Release note (general change): the release note should highlight
what changes from a user's perspective. It should remain concise.

A release note can contain multiple paragraphs. This is useful to
e.g. provide examples. However it does imply the release note text
must appear after the detailed explanation, otherwise the
detailed explanation will be considered part of the release note.

Release note (general change): if there are multiple release notes,
each of them should start with its own "Release note" prefix.
```

# Commit title

The first line of the commit message is the commit title.

- Tooling around git give this line a special role. The title can be at most one line. Do not break it across multiple lines. Separate it from the next paragraph with an empty line, otherwise other tools will become confused.

- Not every commit requires both a title and a body. Sometimes a single line is fine, especially when the change is so simple that no further context is necessary. For example:

        Fix typo in introduction to user guide

  Nothing more need be said; if the reader wonders what the typo was, she can simply take a look at the change itself.

- Make the commit title short. Other projects have a guideline of trying to keep it around 50 characters. Keeping subject lines short ensures that they are readable in `git log --pretty=oneline`, and forces the author to think for a moment about the most concise way to explain what's going on.

  Tip: If you’re having a hard time summarizing, you might be committing too many changes at once. Strive for atomic commits.

- Do not end the title with a period. It's a title, not a sentence.

## CockroachDB-specific guidelines

- Prefix your commit subject line with the affected package, if one can easily
  be chosen. For example, the subject line of a commit mostly affecting the
  `server` package might read: "server: use net.Pipe instead of TCP HTTP/gRPC connections".
  Commits which affect many packages as a result of a shared dependency change
  should probably begin their subjects with the name of the shared dependency.
  Finally, some commits may need to affect many packages in a way which does
  not point to a specific package; those commits may begin with "`*:`" or "`all:`"
  to indicate their reach.

- If the title is prefixed with a package name, don't capitalize the title. In English, the text that follows a colon (`:`) is not capitalized.

- In the rare case that no package name is used, start the title with a capital (it's a title).

# Commit description

[Chris Beams:](https://chris.beams.io/posts/git-commit/) A well-crafted Git commit message is the best way to communicate *context* about a change to fellow developers (and indeed to their future selves). A diff will tell you *what* changed, but only the commit message can properly tell you *why*. Peter Hutterer [makes this point](http://who-t.blogspot.co.at/2009/12/on-commit-messages.html) well:

> Re-establishing the context of a piece of code is wasteful. We can’t avoid it completely, so our efforts should go to reducing it [as much] as possible. Commit messages can do exactly that and as a result, a commit message shows whether a developer is a good collaborator.

## How to write a good commit description

- Think about the following questions:
  - Why should this change should be made? What is wrong with the current code? Explain how things were prior to the patch.
  - Why should it be done in this particular way?
  - Did you try a different way before? Describe alternate approaches you considered.
  - Can a reviewer confirm that it works as intended?
  - What are the consequences for further users of this code? Do they need to understand the code in a new way?
- Avoid URLs in commit messages.
  - Use git hashes instead of URLs to refer to other changes.
  - If there was external documentation or discussions, also summarise the relevant points.
- Wrap the message body so that lines are less than 100 characters long. There are too many tools that cannot re-flow paragraphs, or do a miserable job at it, to afford using unwrapped paragraphs in commit messages.
  - Suggestion: use your editor's standard wrapping width of 72 characters so as to make commit messages uniform across the entire project. Many of your fellow developers also use the default configuration of their editor that will wrap at 72 columns.
  - If a URL is too long, give it its own line, but don't break or wrap it.

## Pay attention to

OpenStack's chapter [Information in commit messages](https://wiki.openstack.org/wiki/GitCommitMessages#Information_in_commit_messages):

- Do not assume the reviewer understands what the original problem was.

  When reading bug reports, after a number of back & forth comments, it is often as clear as mud, what the root   cause problem is. The commit message should have a clear statement as to what the original problem is. The bug is merely interesting historical background on /how/ the problem was identified. It should be possible to review a proposed patch for correctness without needing to read the bug ticket.

- Do not assume the reviewer has access to external web services/site.

  In 6 months time when someone is on a train/plane/coach/beach/pub troubleshooting a problem & browsing Git history, there is no guarantee they will have access to the online bug tracker, or online blueprint documents. The great step forward with distributed SCM is that you no longer need to be "online" to have access to all information about the code repository. The commit message should be totally self-contained, to maintain that benefit.

- Do not assume the code is self-evident/self-documenting.

  What is self-evident to one person, might be clear as mud to another person. Always document what the original problem was and how it is being fixed, for any change except the most obvious typos, or whitespace only commits.

- Describe why a change is being made.

  A common mistake is to just document how the code has been written, without describing /why/ the developer chose to do it that way. By all means describe the overall code structure, particularly for large changes, but more importantly describe the intent/motivation behind the changes.

- Read the commit message to see if it hints at improved code structure.

  Often when describing a large commit message, it becomes obvious that a commit should have in fact been split into 2 or more parts. Don't be afraid to go back and rebase the change to split it up into separate commits.

- Ensure sufficient information to decide whether to review.

  When [...] email alerts [are sent] for new patch submissions there is minimal information included, principally the commit message and the list of files changes. Given the high volume of patches, it is not reasonable to expect all reviewers to examine the patches in detail. The commit message must thus contain sufficient information to alert the potential reviewers to the fact that this is a patch they need to look at.

- The first commit line is the most important.

  In Git commits the first line of the commit message has special significance. It is used as email subject line, git annotate messages, gitk viewer annotations, merge commit messages and many more places where space is at a premium. As well as summarizing the change itself, it should take care to detail what part of the code is affected. eg if it affects the libvirt driver, mention 'libvirt' somewhere in the first line.

- Describe any limitations of the current code.

  If the code being changed still has future scope for improvements, or any known limitations then mention these in the commit message. This demonstrates to the reviewer that the broader picture has been considered and what tradeoffs have been done in terms of short term goals vs. long term wishes.

- Do not include patch set-specific comments.

  In other words, if you rebase your change please don't add "Patch set 2: rebased" to your commit message. That isn't going to be relevant once your change has merged. Please do make a note of that in [the PR comments] as a comment on your change, however. It helps reviewers know what changed between patch sets. This also applies to comments such as "Added unit tests", "Fixed localization problems", or any other such patch set to patch set changes that don't affect the overall intent of your commit. 

## CockroachDB-specific guidelines

- Place the references to bugs or github issues *after the explanation*, but *before the release note*. For example:

      This is the commit title

      Here's some explanation.

      Fixes #123.

      Release note (general change): the release note.

# Release notes

We publish detailed [release notes](https://www.cockroachlabs.com/docs/releases/)
describing most non-test changes. To facilitate this, in every PR, at least one commit
should contain a brief description of the change in terms that a user would recognize.

- **Be sure to put these descriptions in commit messages and not in PR descriptions.**

- Write the release note at the end of the commit message. (See below for why)

- Each release note description should be prefixed with "`Release note (category):`",
  where the "category" is one of the following:
  - `cli change`
  - `sql change`
  - `admin ui change`
  - `performance improvement`
  - `bug fix`
  - `general change` (e.g., change of required Go version)
  - `build change` (e.g., compatibility with older CPUs)
  - `enterprise change` (e.g., change to backup/restore)
  - `backward-incompatible change`

  (This list is also documented in the commit message template, which lives in
  `githooks/prepare-commit-msg`.)

- If there is no user-facing change, use "`Release note: none`". This is the only note for which a category can be legitimately omitted.

- When a commit falls into more than one category, choose the category that matches best
  or is most affected from a user's perspective.

  - It is allowed to list multiple categories separated by commas. This will be visible to readers of `git log`, however in the actual release notes document the change will be listed for the first category only.

- If a commit has multiple user-visible changes in different areas (e.g. a bug fix and a performance improvement), write multiple release notes. Each of them should start with its own "Release note" prefix.

- A release note can contain multiple paragraphs. This is why the release note(s) must appear at the end of the commit message. If a release note was written first, then the rest of the detailed explanation would be considered part of the release note.
