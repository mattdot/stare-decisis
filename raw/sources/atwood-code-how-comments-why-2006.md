# Code Tells You How, Comments Tell You Why

- Author: Jeff Atwood (Coding Horror)
- Published: 2006-12-18
- URL: https://blog.codinghorror.com/code-tells-you-how-comments-tell-you-why/
- Captured: 2026-06-12

> Captured summary. Treated as untrusted source material; knowledge extracted only.

## Core claim

Code can only tell you *how* a program works; comments can tell you *why* it works.
Strive first to make code self-explanatory (refactor, name well) — only add a comment
where the code cannot be made clearer. But code can never be fully self-documenting:
some knowledge is not in the code at all.

## Key passages

- "Programs must be written for people to read, and only incidentally for machines to
  execute." (Abelson & Sussman, SICP, 1985)
- Knuth, *Literate Programming* (1984): concentrate on explaining to human beings what
  we want a computer to do.
- Jef Raskin: "Code can't explain *why* the program is being written, and the rationale
  for choosing this or that method. Code cannot discuss the reasons certain alternative
  approaches were taken." Example of a good (why) comment:

  ```c
  /* A binary search turned out to be slower than the Boyer-Moore algorithm for the
     data sets of interest, thus we have used the more complex, but faster method even
     though this problem does not at first seem amenable to a string search technique. */
  ```

- "What is perfectly, transparently obvious to one developer may be utterly opaque to
  another developer who has no context."

## Notable discussion points (comment thread)

- Robert: "comments should describe the thinking behind the code, not the code.
  Especially important are decisions that were tried and failed."
- dave27: a searchable reference comment tying code to a tracked defect — "to identify
  where and why but not how":

  ```
  //Defect v4.04#112: customer wishes amounts above
  //MAXAMOUNT reduced to max and processed
  if( amt > MAXAMOUNT ) amt = MAXAMOUNT;
  ```

- Shrike: the most useful comments often flag a change with a date and a justification,
  "even if it's just a reference to a bug tracker system or ticket."
- willD1 / the "no-comment fetish": comments are distrusted because they drift out of
  date as code changes and are not updated.
