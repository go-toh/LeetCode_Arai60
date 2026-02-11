# Step1
- 自力では解答できず
  - 連結リストが値と次の要素のポインタを持つということは知識として知っていたが、Example1の図とInputの意図が理解できなかった
  - []を見てリストが渡される？などと勘違い。headが連結リストの最初の要素そのものであるとわかっていなかった
- 解答を探すと、フロイドの循環検出法を使う方法と、集合を使用して同じ要素にアクセスしたか判定する方法の2つがあることがわかった
  - 集合を使用して実装。

```python
class Solution:
    def hasCycle(self, head: Optional[ListNode]) -> bool:
        history = set()
        while head is not None:
            if head in history:
                return True
            else:
                history.add(head)
            head = head.next

        return False
```

# Step2
- 早期リターンを使用した方法に修正
- 気になったこと
  - historyという命名は適切か
  - set()とwhileの間は一行開けたほうがよいか

```python
class Solution:
    def hasCycle(self, head: Optional[ListNode]) -> bool:
        history = set()

        while head is not None:
            if head in history:
                return True
            
            history.add(head)
            head = head.next

        return False
```
# Step3

- 約5mで完了。次からはストップウォッチで測る。

```python
class Solution:
    def hasCycle(self, head: Optional[ListNode]) -> bool:

        history = set()

        while head is not None:
            if head in history:
                return True
            
            history.add(head)
            head = head.next

        return False
```

