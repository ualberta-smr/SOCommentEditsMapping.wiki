```
all_questions = get all questions
all_answers = get all answers
all_comments = get all comments 
all_edits = get all edits # that changed code blocks

for each edit
	candidate_comments = ALL UNMARKED comments BEFORE the update ordered oldest to newest
	for i < comments
		if update has code changes in comment_i:
			mark comment_i as "updated"
		else:
			if comment_i+1 author is the same as the answer author:
				mark comment_i as "acknowledged"
				skip to comment_i+2
			else:
				if heuristics say comment_i warrants update:
					mark comment_i as "warrant update"
				else:
					mark comment_i as "unknown"
				
```