# Iteration 1 Domain Model
![model1](https://github.com/user-attachments/assets/7ef2deaf-e415-46b6-851a-3547303c7ed1)

# Iteration 3 Domain Model
![model3](https://github.com/user-attachments/assets/ed3d0c81-43d0-4ef8-8abc-19975462c48c)
```
def vote(choice:Choice):
    return Vote.objects.filter(choice="choice").count()
```