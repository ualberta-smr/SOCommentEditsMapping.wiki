```
check_code_change(comment, edit):
    if edit makes code change and code is same in comment:
        return true
    return false

check_same_author(comment, edit):
    if comment author same as edit author:
        return true
    return false 

main():
    all_questions = get all questions
    all_answers = get all answers
    all_comments = get all comments 
    all_edits = get all edits # that changed code blocks

    for each edit:
        candidate_comments = ALL UNMARKED comments BEFORE the update ordered oldest to newest
        for comment_i in candidate_comments:
            if comment_i not marked:
                if comment_i has code:
                    # Code change MUST include code in comment_i
                    if check_code_change(comment_i, edit):
                        mark comment_i as "UPDATE"
                    else:
                        comment_i+1 = retrieve next comment
                        if check_same_author(comment_i+1, edit):
                            mark comment_i as "ACKNOWLEDGED"
                            mark comment_i+1 as "ACKNOWLEDGES_PREVIOUS_COMMENT"
                        else:
                            mark comment_i as "NOT_ACKNOWLEDGED"
                else:
                    if comment_i matches keyword patterns:
                        if check_code_change(comment_i, edit):
                            mark comment_i as "UPDATE"
                        else:
		            comment_i+1 = retrieve next comment
                            if check_same_author(comment_i+1, edit):
                                mark comment_i as "ACKNOWLEDGED"
                                mark comment_i+1 as "ACKNOWLEDGES_PREVIOUS_COMMENT"
                            else:
                                mark comment_i as "NOT_ACKNOWLEDGED"
                    else:
                        if comment_i matches question patterns:
                            comment_i+1 = retrieve next comment
                            if check_same_author(comment_i+1, edit):
                                mark comment_i as "ACKNOWLEDGED"
                                mark comment_i+1 as "ACKNOWLEDGES_PREVIOUS_COMMENT"
                            else:
                                mark comment_i as "NOT_ACKNOWLEDGED"
                        else:
                            mark_comment_i as "UNKNOWN"
```