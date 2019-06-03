```
get all questions
get all answers
get all comments # that has code
get all updates # that changed code blocks

for each update
	comments = ALL UNMARKED comments BEFORE the update ordered oldest to newest
	for all those comments
		if update has code changes in comment:
			mark comment as "updated"
		else:
			if next comment author is the same as the answer author:
				mark comment as "acknowledged"
				skip to next next comment
			else:
				if heuristics say comment warrants update:
					mark comment as "warrant update"
				else:
					mark comment as "unknown"
				
```