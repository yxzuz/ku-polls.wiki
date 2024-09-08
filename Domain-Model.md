## iteration 1
![iteration1](https://github.com/yxzuz/ku-polls/blob/main/wiki_images/iteration1.png)

## iteration 2
![iteration2](https://github.com/yxzuz/ku-polls/blob/main/wiki_images/iteration2.png)

## iteration 3
![iteration3](https://github.com/yxzuz/ku-polls/blob/main/wiki_images/iteration3.png)

```
def votes(choice: Choice) -> int:
        """Return the total number of votes for a choice."""
        return Votes.objects.filter(choice_text=choice.text).count()
```