There are a few important design decisions made when exploring this project. 

1. Multiple comments can be linked to one edit. But one comment can not be linked to multiple edits. This is because having a many-to-many mapping will increase the number of false positives. Ex. if the code snippet in the answer is edited multiple times and each of those edits was to address a specific comment, we would match comments and edits that were unrelated because all the edits were on the same code snippet.

2. When manually analyzing a thread and assigning comment-edit pairs it was decided to relate the first comment of a conversation with the corresponding edit.
An example is StackOverflow answer thread [53574609](https://stackoverflow.com/questions/53574382/post-method-using-dto/53574609#53574609). Here we decided the first comment by Viola at Dec 1 '18 at 20:42 was the "causing comment". Even though the second comment by Chirdeep Tomar at Dec 1 '18 at 20:46

3. When manually analyzing a thread and assigning comment-edit pairs it was decided to relate the first edit that addresses a comment to the comment. i.e., when multiple edits are made to address a comment we only link the first edit.
An example is StackOverflow answer thread [50130390](https://stackoverflow.com/questions/50124348/sorted-stream-derived-from-infinite-stream-fails-to-iterate/50130390#50130390). Here there are two edits made in response to the first comment by Holger on May 2 '18 at 14:13. We link the first of the edits (Edit 2) to the comment.