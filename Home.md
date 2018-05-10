# Democracy Works Coding Exercise

## Getting started

To complete this coding exercise:

1. We're assuming you already have `git` installed. But if not,
install that. You can find instructions at
[git-scm.com](https://git-scm.com/)
1. Install the Clojure project management and build tool
[Leiningen](https://leiningen.org) (if you haven't already).
    1. On macOS this is most easily accomplished via running `brew install
    leiningen` (you must have [Homebrew](https://brew.sh) installed, though).
    1. If you already have Leiningen installed, make sure you've upgraded to version
    2.8.1 (with `lein upgrade`). Version 2.8.0 had bugs that prohibit many Leiningen
    plugins from working, including one used by the project.
1. Run `lein new dw-code-exercise my-exercise`.
1. Run `cd my-exercise` and follow the instructions printed out by the
`lein new ...` command above.

## About the exercise

We want to be respectful of your time, so we only want you to spend 2 hours on
this exercise. Once you've spent that much time on it, please turn it in to us
by running the command `lein submit` and following the instructions it prints out.
While we will be evaluating how much of the project you complete, we know that 2
hours isn't enough time to do a thorough and complete job on all of it, and we're
not expecting you to. We just want to see what you get working in that amount of time.

After submission, if we decide to proceed with your application, we will assign
a Democracy Works developer to pair with you on improvements to your exercise.

**NOTE**: Make sure that you keep your submission anonymous. The leiningen
template you'll be using will include a local `.git/config` file that overrides
your global name and email values on your commits. But please do not include
other identifying information in your code, commit messages, UI strings, etc.
This is an important part of our evaluation process and helps us mitigate
subconscious bias when evaluating everyone's coding submissions. Thank you!