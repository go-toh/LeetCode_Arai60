# Step1
- 問題の理解
  - 連結リストが与えられる。重複した要素を削除し、ソートしたリストを返す
- 自力で正答できず
- 検討した方法(エラーで完成できず)
  - 新しくListNodeを用意し、重複しない値を格納していこうとした
    - LinkedListの扱いに慣れていない気がする
    - ChatGPTで通るコードを確認した
      - dummy = ListNode(0)を用意し、今の要素と次の要素が異なるときのみ、tail.next = ListNode(node.val)で格納していく。
      - 今回の場合、わざわざ新しいListNodeを作成する必要はない。
``` python
class Solution:
    def deleteDuplicates(self, head: Optional[ListNode]) -> Optional[ListNode]:
        if not head:
            return None

        dummy = ListNode(0)
        tail = dummy
        node = head

        while node:
            if node.next and node.val == node.next.val:
                node = node.next
            else:
                tail.next = ListNode(node.val)
                tail = tail.next
                node = node.next

        return dummy.next
```

- 採用した方法
  - 今の要素と次の要素が同じ場合、参照先をさらに次の要素に更新する。異なる場合は次に進む
```python
class Solution:
    def deleteDuplicates(self, head: Optional[ListNode]) -> Optional[ListNode]:
        node = head

        while node is not None and node.next is not None:
            if node.val == node.next.val:
                node.next = node.next.next
            else:
                node = node.next
                
        return head
```

# Step2
- step1の修正はなし
- https://discord.com/channels/1084280443945353267/1195700948786491403/1196399353116499970
  - step1を実装したときは引数で受け取った連結リストの構造を変更してしまってよいのかと思ったが、filter関数と思えば納得できる
  - 上記の隣りの要素が同じ間参照先を更新していく方法を実装
``` python
class Solution:
    def deleteDuplicates(self, head: Optional[ListNode]) -> Optional[ListNode]:
        node = head

        while node:
            while node.next and node.val == node.next.val:
                node.next = node.next.next

            node = node.next

        return head
```
- 最初に検討した新しいListNodeを返す方法を実装

# Step3
- step1で採用した方法が一番手作業で説明しやすく感じる
- 約1m
``` python
class Solution:
    def deleteDuplicates(self, head: Optional[ListNode]) -> Optional[ListNode]:
        node = head

        while node and node.next:
            if node.val == node.next.val:
                node.next = node.next.next
            else:
                node = node.next
                
        return head
```

