# Step1
- 前問(141)から以下の点を変更すると理解
  - 連結リストが循環する場合、循環した時点のノードを返す
  - 連結リストが循環しない場合、nullを返す
- 前問と同様、集合を使用して同一のノードが存在した場合循環していると判定
- returnで返す値だけ変更

```python
class Solution:
    def detectCycle(self, head: Optional[ListNode]) -> Optional[ListNode]:
        visited = set()
        node = head

        while node is not None:
            if node in visited:
                return node

            visited.add(node)
            node = node.next

        return None
```

- フロイドの循環検出法で実装してみる
  - fastとslowを用意
  - fastは2つ先に進み、slowは1つ先に進む。
  - 連結リストが循環する場合、fastとslowが一致する
  - 上記までは実装できたが、循環の開始地点を求める方法が分からず
    - headとfastとslowの一致地点を1つずつ進めていく
    - 2つが一致したときが循環の開始地点になる(理屈はよくわからず...)
```python
class Solution:
    def detectCycle(self, head: Optional[ListNode]) -> Optional[ListNode]:
        fast = head
        slow = head
        meet = False

        while fast is not None and fast.next is not None:
            fast = fast.next.next
            slow = slow.next

            if fast is slow:
                meet = True
                break

        if not meet:
            return None
        
        node = head

        while node is not fast:
            node = node.next
            fast = fast.next

        return node
```
# Step2
- 集合を使用する方法：修正の必要なしと判断
```python
class Solution:
    def detectCycle(self, head: Optional[ListNode]) -> Optional[ListNode]:
        visited = set()
        node = head

        while node is not None:
            if node in visited:
                return node

            visited.add(node)
            node = node.next

        return None
```
- フロイドの循環検出：修正の必要なし?
```python
class Solution:
    def detectCycle(self, head: Optional[ListNode]) -> Optional[ListNode]:
        fast = head
        slow = head
        meet = False

        while fast is not None and fast.next is not None:
            fast = fast.next.next
            slow = slow.next

            if fast is slow:
                meet = True
                break

        if not meet:
            return None
        
        node = head

        while node is not fast:
            node = node.next
            fast = fast.next

        return node
```

# Step3
- 集合を使用する方法
  - 00m58s
```python
class Solution:
    def detectCycle(self, head: Optional[ListNode]) -> Optional[ListNode]:
        visited = set()
        node = head

        while node is not None:
            if node in visited:
                return node

            visited.add(node)
            node = node.next

        return None
```

- フロイドの循環検出法
  - 01m57s
```python
class Solution:
    def detectCycle(self, head: Optional[ListNode]) -> Optional[ListNode]:
        fast = head
        slow = head
        meet = False

        while fast is not None and fast.next is not None:
            fast = fast.next.next
            slow = slow.next

            if fast is slow:
                meet = True
                break

        if not meet:
            return None

        node = head

        while node is not fast:
            node = node.next
            fast = fast.next

        return node
```