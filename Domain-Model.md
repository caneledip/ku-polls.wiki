# Iteration 1 Domain Model
![model1](https://github.com/user-attachments/assets/7ef2deaf-e415-46b6-851a-3547303c7ed1)

# Iteration 3 Domain Model
![model3](https://github.com/user-attachments/assets/54f77052-60ef-42d7-a539-f3f97c0c8899)

```
def vote(choice:Choice):
    return Vote.objects.filter(choice="choice").count()
```