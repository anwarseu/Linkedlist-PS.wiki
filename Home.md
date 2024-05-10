**0. Node Class Definition:**
```kotlin
class ListNode(var `val`: Int) {
    var next: ListNode? = null
}
```

**1. Create a Linked List:**
```kotlin
fun createLinkedList(arr: IntArray): ListNode? {
    val dummy = ListNode(0)
    var current = dummy
    for (value in arr) {
        current.next = ListNode(value)
        current = current.next!!
    }
    return dummy.next
}
```

**2. Print Linked List:**
```kotlin
fun printLinkedList(head: ListNode?) {
    var current = head
    while (current != null) {
        print("${current.`val`} ")
        current = current.next
    }
}
```

**3. Get Length of Linked List:**
```kotlin
fun getLength(head: ListNode?): Int {
    var length = 0
    var current = head
    while (current != null) {
        length++
        current = current.next
    }
    return length
}
```

**4. Insert at Beginning:**
```kotlin
fun insertAtBeginning(head: ListNode?, value: Int): ListNode {
    val newNode = ListNode(value)
    newNode.next = head
    return newNode
}
```

**5. Insert at End:**
```kotlin
fun insertAtEnd(head: ListNode?, value: Int): ListNode {
    val newNode = ListNode(value)
    if (head == null) return newNode
    var current = head
    while (current?.next != null) {
        current = current.next
    }
    current?.next = newNode
    return head
}
```

**6. Insert at Position:**
```kotlin
fun insertAtPosition(head: ListNode?, value: Int, position: Int): ListNode? {
    if (position < 0) return head
    if (position == 0) return insertAtBeginning(head, value)
    val newNode = ListNode(value)
    var current = head
    var index = 0
    while (index < position - 1 && current?.next != null) {
        current = current.next
        index++
    }
    if (current == null) return head
    newNode.next = current.next
    current.next = newNode
    return head
}
```

**7. Delete at Beginning:**
```kotlin
fun deleteAtBeginning(head: ListNode?): ListNode? {
    return head?.next
}
```

**8. Delete at End:**
```kotlin
fun deleteAtEnd(head: ListNode?): ListNode? {
    if (head?.next == null) return null
    var current = head
    var prev: ListNode? = null
    while (current?.next != null) {
        prev = current
        current = current.next
    }
    prev?.next = null
    return head
}
```

**9. Delete at Position:**
```kotlin
fun deleteAtPosition(head: ListNode?, position: Int): ListNode? {
    if (head == null || position < 0) return head
    if (position == 0) return deleteAtBeginning(head)
    var current = head
    var prev: ListNode? = null
    var index = 0
    while (index < position && current != null) {
        prev = current
        current = current.next
        index++
    }
    if (current == null) return head
    prev?.next = current.next
    return head
}
```

**10. Search in Linked List:**
```kotlin
fun search(head: ListNode?, target: Int): Boolean {
    var current = head
    while (current != null) {
        if (current.`val` == target) return true
        current = current.next
    }
    return false
}
```

**11. Get Nth Node in Linked List:**
```kotlin
fun getNthNode(head: ListNode?, n: Int): ListNode? {
    var current = head
    var count = 0
    while (current != null) {
        if (count == n) return current
        current = current.next
        count++
    }
    return null
}
```

**12. Get Middle Node of Linked List:**
```kotlin
fun getMiddleNode(head: ListNode?): ListNode? {
    var slow = head
    var fast = head
    while (fast?.next != null) {
        slow = slow?.next
        fast = fast.next?.next
    }
    return slow
}
```

**13. Check if Linked List is Palindrome:**
```kotlin
fun isPalindrome(head: ListNode?): Boolean {
    val stack = Stack<Int>()
    var current = head
    while (current != null) {
        stack.push(current.`val`)
        current = current.next
    }
    current = head
    while (current != null) {
        if (current.`val` != stack.pop()) return false
        current = current.next
    }
    return true
}
```

**14. Reverse Linked List (Iterative):**
```kotlin
fun reverseListIterative(head: ListNode?): ListNode? {
    var prev: ListNode? = null
    var current = head
    while (current != null) {
        val nextTemp = current.next
        current.next = prev
        prev = current
        current = nextTemp
    }
    return prev
}
```

**15. Reverse Linked List (Recursive):**
```kotlin
fun reverseListRecursive(head: ListNode?): ListNode? {
    if (head?.next == null) return head
    val newHead = reverseListRecursive(head.next)
    head.next?.next = head
    head.next = null
    return newHead
}
```

**16. Merge Two Sorted Lists:**
```kotlin
fun mergeTwoLists(l1: ListNode?, l2: ListNode?): ListNode? {
    var dummy = ListNode(0)
    var current = dummy
    var l1Current = l1
    var l2Current = l2
    while (l1Current != null && l2Current != null) {
        if (l1Current.`val` < l2Current.`val`) {
            current.next = l1Current
            l1Current = l1Current.next
        } else {
            current.next = l2Current
            l2Current = l2Current.next
        }
        current = current.next!!
    }
    if (l1Current != null) current.next = l1Current
    if (l2Current != null) current.next = l2Current
    return dummy.next
}
```

**17. Remove Duplicates from Sorted List:**
```kotlin
fun deleteDuplicates(head: ListNode?): ListNode? {
    var current = head
    while (current != null && current.next != null) {
        if (current.`val` == current.next!!.`val`) {
            current.next = current.next!!.next
        } else {
            current = current.next
        }
    }
    return head
}
```

**18. Rotate List Right by k Places:**
```kotlin
fun rotateRight(head: ListNode?, k: Int): ListNode? {
    if (head == null || k == 0) return head
    var length = 1
    var current = head
    while (current?.next != null) {
        current = current.next
        length++
    }
    current?.next = head // make it circular
    var newTail = head
    for (i in 0 until length - (k % length) - 1) {
        newTail = newTail?.next
    }
    val newHead = newTail?.next
    newTail?.next = null
    return newHead
}
```

**19. Swap Nodes in Pairs:**
```kotlin
fun swapPairs(head: ListNode?): ListNode? {
    val dummy = ListNode(0)
    dummy.next = head
    var current: ListNode? = dummy
    while (current?.next != null && current.next?.next != null) {
        val first = current.next
        val second = current.next?.next
        first?.next = second?.next
        current.next = second
        second?.next = first
        current = first
    }
    return dummy.next
}
```

**20. Add Two Numbers Represented as Linked Lists:**
```kotlin
fun addTwoNumbers(l1: ListNode?, l2: ListNode?): ListNode? {
    var carry = 0
    var l1Current = l1
    var l2Current = l2
    val dummy = ListNode(0)
    var current: ListNode? = dummy
    while (l1Current != null || l2Current != null) {
        val x = l1Current?.`val` ?: 0
        val y = l2Current?.`val` ?: 0
        val sum = carry + x + y
        carry = sum / 10
        current?.next = ListNode(sum % 10)
        current = current?.next
        l1Current = l1Current?.next
        l2Current = l2Current?.next
    }
    if (carry > 0) {
        current?.next = ListNode(carry)
    }
    return dummy.next
}
```

**21. Intersection of Two Linked Lists:**
```kotlin
fun getIntersectionNode(headA: ListNode?, headB: ListNode?): ListNode? {
    var p1 = headA
    var p2 = headB
    while (p1 != p2) {
        p1 = if (p1 == null) headB else p1.next
        p2 = if (p2 == null) headA else p2.next
    }
    return p1
}
```

**22. Detect a Cycle in Linked List:**
```kotlin
fun hasCycle(head: ListNode?): Boolean {
    var slow = head
    var fast = head
    while (fast?.next != null && fast.next?.next != null) {
        slow = slow?.next
        fast = fast.next?.next
        if (slow == fast) return true
    }
    return false
}
```

**23. Detect Cycle Start Node:**
```kotlin
fun detectCycleStart(head: ListNode?): ListNode? {
    var slow = head
    var fast = head
    var hasCycle = false
    while (fast?.next != null && fast.next?.next != null) {
        slow = slow?.next
        fast = fast.next?.next
        if (slow == fast) {
            hasCycle = true
            break
        }
    }
    if (!hasCycle) return null
    slow = head
    while (slow != fast) {
        slow = slow?.next
        fast = fast?.next
    }
    return slow
}
```

**24. Remove Nth Node From End of List:**
```kotlin
fun removeNthFromEnd(head: ListNode?, n: Int): ListNode? {
    val dummy = ListNode(0)
    dummy.next = head
    var first: ListNode? = dummy
    var second: ListNode? = dummy
    // Move first pointer so that the gap between first and second is n nodes apart
    repeat(n + 1) {
        first = first?.next
    }
    // Move first to the end, maintaining the gap
    while (first != null) {
        first = first?.next
        second = second?.next
    }
    // Remove the node after second
    second?.next = second?.next?.next
    return dummy.next
}
```

**25. Partition List Around a Value:**
```kotlin
fun partition(head: ListNode?, x: Int): ListNode? {
    var lessHead: ListNode? = ListNode(0)
    var moreHead: ListNode? = ListNode(0)
    var less = lessHead
    var more = moreHead
    var current = head
    while (current != null) {
        if (current.`val` < x) {
            less?.next = current
            less = less?.next
        } else {
            more?.next = current
            more = more?.next
        }
        current = current.next
    }
    more?.next = null // End the "more" list
    less?.next = moreHead?.next // Connect less and more lists
    return lessHead?.next
}
```

**26. Clone a Linked List with Random Pointers:**
```kotlin
fun copyRandomList(head: ListNode?): ListNode? {
    val map = HashMap<ListNode, ListNode>()
    var current = head
    // First pass: create copies of nodes without random pointers
    while (current != null) {
        map[current] = ListNode(current.`val`)
        current = current.next
    }
    current = head
    // Second pass: link the nodes including random pointers
    while (current != null) {
        map[current]?.next = map[current?.next]
        map[current]?.random = map[current?.random]
        current = current.next
    }
    return map[head]
}
```

**27. Flatten a Multilevel Doubly Linked List:**
```kotlin
class Node(var `val`: Int) {
    var prev: Node? = null
    var next: Node? = null
    var child: Node? = null
}

fun flatten(head: Node?): Node? {
    var current = head
    while (current != null) {
        if (current.child != null) {
            val next = current.next
            val child = flatten(current.child)
            current.next = child
            child?.prev = current
            current.child = null
            var temp = child
            while (temp?.next != null) {
                temp = temp.next
            }
            temp?.next = next
            next?.prev = temp
        }
        current = current.next
    }
    return head
}
```

**28. Sort a Linked List (Merge Sort):**
```kotlin
fun sortList(head: ListNode?): ListNode? {
    if (head?.next == null) return head
    val middle = getMiddleNode(head)
    val nextToMiddle = middle?.next
    middle?.next = null
    var left = sortList(head)
    var right = sortList(nextToMiddle)
    return merge(left, right)
}

fun merge(left: ListNode?, right: ListNode?): ListNode? {
    if (left == null) return right
    if (right == null) return left
    return if (left.`val` < right.`val`) {
        left.next = merge(left.next, right)
        left
    } else {
        right.next = merge(left, right.next)
        right
    }
}
```

**29. Reverse Nodes in k-Group:**
```kotlin
fun reverseKGroup(head: ListNode?, k: Int): ListNode? {
    var current = head
    var count = 0
    while (current != null && count != k) {
        current = current.next
        count++
    }
    if (count == k) {
        current = reverseKGroup(current, k)
        while (count-- > 0) {
            val temp = head?.next
            head?.next = current
            current = head
            head = temp
        }
        head = current
    }
    return head
}
```

**30. Remove Duplicates from Unsorted List:**
```kotlin
fun removeDuplicatesUnsorted(head: ListNode?): ListNode? {
    val set = HashSet<Int>()
    var prev: ListNode? = null
    var current = head
    while (current != null) {
        if (set.contains(current.`val`)) {
            prev?.next = current.next
        } else {
            set.add(current.`val`)
            prev = current
        }
        current = current.next
    }
    return head
}
```

**31. Rotate List Left by k Places:**
```kotlin
fun rotateLeft(head: ListNode?, k: Int): ListNode? {
    if (head == null || k == 0) return head
    var length = 1
    var current = head
    while (current?.next != null) {
        current = current.next
        length++
    }
    current?.next = head // make it circular
    for (i in 0 until length - (k % length)) {
        current = current?.next
    }
    val newHead = current?.next
    current?.next = null
    return newHead
}
```

**32. Reverse Linked List in Group of Size k:**
```kotlin
fun reverseInGroup(head: ListNode?, k: Int): ListNode? {
    var current = head
    var next: ListNode? = null
    var prev: ListNode? = null
    var count = 0
    while (count < k && current != null) {
        next = current.next
        current.next = prev
        prev = current
        current = next
        count++
    }
    if (next != null) {
        head?.next = reverseInGroup(next, k)
    }
    return prev
}
```

**33. Merge k Sorted Lists:**
```kotlin
fun mergeKLists(lists: Array<ListNode?>): ListNode? {
    if (lists.isEmpty()) return null
    var interval = 1
    while (interval < lists.size) {
        for (i in 0 until lists.size - interval step interval * 2) {
            lists[i] = merge(lists[i], lists[i + interval])
        }
        interval *= 2
    }
    return lists[0]
}
```

**34. Reorder List:**
```kotlin
fun reorderList(head: ListNode?) {
    if (head?.next == null) return
    // Find the middle of the list
    var slow = head
    var fast = head
    while (fast?.next != null && fast.next?.next != null) {
        slow = slow?.next
        fast = fast.next?.next
    }
    var prev: ListNode? = null
    var current = slow?.next
    slow?.next = null // break the list into two halves
    // Reverse the second half
    while (current != null) {
        val nextTemp = current.next
        current.next = prev
        prev = current
        current = nextTemp
    }
    var first = head
    var second = prev
    // Merge the two halves
    while (second?.next != null) {
        val firstTemp = first?.next
        val secondTemp = second.next
        first?.next = second
        second.next = firstTemp
        first = firstTemp
        second = secondTemp
    }
}
```

**35. Delete Nodes with Greater Value on Right Side:**
```kotlin
fun deleteNodesWithGreaterValuesOnRight(head: ListNode?): ListNode? {
    var current = reverseListIterative(head)
    var maxSoFar = current?.`val`
    var temp: ListNode?
    while (current?.next != null) {
        if (current.next!!.`val` < maxSoFar!!) {
            temp = current.next
            current.next = temp?.next
            temp?.next = null
        } else {
            maxSoFar = current.next!!.`val`
            current = current.next
        }
    }
    return reverseListIterative(reverseListIterative(current))
}
```

**36. Split Linked List in Parts:**
```kotlin
fun splitListToParts(root: ListNode?, k: Int): Array<ListNode?> {
    var length = 0
    var current = root
    while (current != null) {
        length++
        current = current.next
    }
    val result = arrayOfNulls<ListNode>(k)
    val size = length / k
    val remainder = length % k
    current = root
    var prev: ListNode? = null
    for (i in 0 until k) {
        result[i] = current
        for (j in 0 until size + if (i < remainder) 1 else 0) {
            prev = current
            current = current?.next
        }
        prev?.next = null
    }
    return result
}
```

**37. Add Two Numbers II:**
```kotlin
fun addTwoNumbersII(l1: ListNode?, l2: ListNode?): ListNode? {
    var stack1 = Stack<Int>()
    var stack2 = Stack<Int>()
    var p1 = l1
    var p2 = l2
    while (p1 != null) {
        stack1.push(p1.`val`)
        p1 = p1.next
    }
    while (p2 != null) {
        stack2.push(p2.`val`)
        p2 = p2.next
    }
    var carry = 0
    var result: ListNode? = null
    while (!stack1.isEmpty() || !stack2.isEmpty() || carry != 0) {
        var sum = carry
        if (!stack1.isEmpty()) sum += stack1.pop()
        if (!stack2.isEmpty()) sum += stack2.pop()
        carry = sum / 10
        val newNode = ListNode(sum % 10)
        newNode.next = result
        result = newNode
    }
    return result
}
```

**38. Odd Even Linked List:**
```kotlin
fun oddEvenList(head: ListNode?): ListNode? {
    if (head?.next == null) return head
    var odd = head
    var even = head.next
    var evenHead = even
    while (even?.next != null) {
        odd?.next = even.next
        odd = odd?.next
        even.next = odd?.next
        even = even.next
    }
    odd?.next = evenHead
    return head
}
```

**39. Remove Zero Sum Consecutive Nodes from Linked List:**
```kotlin
fun removeZeroSumSublists(head: ListNode?): ListNode? {
    val dummy = ListNode(0)
    dummy.next = head
    var prefixSum = 0
    val map = mutableMapOf<Int, ListNode?>()
    var current = dummy
    while (current != null) {
        prefixSum += current.`val`
        if (map.containsKey(prefixSum)) {
            var temp: ListNode? = map[prefixSum]?.next
            var sum = prefixSum + temp!!.`val`
            while (sum != prefixSum) {
                map.remove(sum)
                temp = temp?.next
                sum += temp!!.`val`
            }
            map[prefixSum]?.next = current.next
        } else {
            map[prefixSum] = current
        }
        current = current.next!!
    }
    return dummy.next
}
```

**40. Reverse Alternate K Nodes in a Linked List:**
```kotlin
fun reverseAlternateKNodes(head: ListNode?, k: Int): ListNode? {
    var current = head
    var prev: ListNode? = null
    var next: ListNode?
    var count = 0
    // Reverse k nodes
    while (count < k && current != null) {
        next = current.next
        current.next = prev
        prev = current
        current = next
        count++
    }
    // Skip next k nodes
    count = 0
    while (count < k - 1 && current != null) {
        current = current.next
        count++
    }
    // Recur for the remaining list
    if (current != null) {
        current.next = reverseAlternateKNodes(current.next, k)
    }
    // Return the new head of the reversed sublist
    return prev
}
```

**41. Insertion Sort on Linked List:**
```kotlin
fun insertionSortList(head: ListNode?): ListNode? {
    val dummy = ListNode(0)
    var current = head
    var prev: ListNode?
    var next: ListNode?
    while (current != null) {
        next = current.next
        prev = dummy
        while (prev?.next != null && prev.next!!.`val` < current.`val`) {
            prev = prev.next
        }
        current.next = prev?.next
        prev?.next = current
        current = next
    }
    return dummy.next
}
```

**42. Reverse Nodes in Each Group of Size k:**
```kotlin
fun reverseKGroup(head: ListNode?, k: Int): ListNode? {
    var current = head
    var next: ListNode?
    var prev: ListNode? = null
    var count = 0
    // Reverse k nodes
    while (count < k && current != null) {
        next = current.next
        current.next = prev
        prev = current
        current = next
        count++
    }
    // Recur for the remaining list
    if (next != null) {
        head?.next = reverseKGroup(next, k)
    }
    // Return the new head of the reversed sublist
    return prev
}
```

**43. Swap Nodes in Pairs (Recursive):**
```kotlin
fun swapPairsRecursive(head: ListNode?): ListNode? {
    if (head?.next == null) return head
    val newHead = head.next
    head.next = swapPairsRecursive(newHead?.next)
    newHead?.next = head
    return newHead
}
```

**44. Split Linked List into Two Halves:**
```kotlin
fun splitListIntoTwoHalves(head: ListNode?): Array<ListNode?> {
    var slow = head
    var fast = head?.next
    while (fast != null && fast.next != null) {
        slow = slow?.next
        fast = fast.next?.next
    }
    val firstHalf = head
    val secondHalf = slow?.next
    slow?.next = null
    return arrayOf(firstHalf, secondHalf)
}
```

**45. Intersection of Two Linked Lists (Hashing):**
```kotlin
fun getIntersectionNodeHashing(headA: ListNode?, headB: ListNode?): ListNode? {
    val set = HashSet<ListNode>()
    var currentA = headA
    while (currentA != null) {
        set.add(currentA)
        currentA = currentA.next
    }
    var currentB = headB
    while (currentB != null) {
        if (set.contains(currentB)) return currentB
        currentB = currentB.next
    }
    return null
}
```

**46. Intersection of Two Linked Lists (Two Pointers):**
```kotlin
fun getIntersectionNodePointers(headA: ListNode?, headB: ListNode?): ListNode? {
    var p1 = headA
    var p2 = headB
    while (p1 != p2) {
        p1 = if (p1 == null) headB else p1.next
        p2 = if (p2 == null) headA else p2.next
    }
    return p1
}
```

**47. Remove Nth Node From End of List (One Pass):**
```kotlin
fun removeNthFromEndOnePass(head: ListNode?, n: Int): ListNode? {
    val dummy = ListNode(0)
    dummy.next = head
    var first: ListNode? = dummy
    var second: ListNode? = dummy
    // Move first pointer so that the gap between first and second is n nodes apart
    repeat(n + 1) {
        first = first?.next
    }
    // Move first to the end, maintaining the gap
    while (first != null) {
        first = first?.next
        second = second?.next
    }
    // Remove the node after second
    second?.next = second?.next?.next
    return dummy.next
}
```

**48. Reverse Even Nodes in a Linked List:**
```kotlin
fun reverseEvenNodes(head: ListNode?): ListNode? {
    var even: ListNode? = head?.next
    var prev: ListNode? = null
    var next: ListNode?
    while (even != null) {
        next = even.next
        even.next = prev
        prev = even
        even = next?.next
    }
    var current = head
    while (prev != null) {
        next = prev.next
        prev.next = current?.next
        current?.next = prev
        current = prev.next
        prev = next
    }
    return head
}
```

**49. Remove Middle Node of a Linked List:**
```kotlin
fun removeMiddleNode(head: ListNode?): ListNode? {
    if (head?.next == null) return null // list has 0 or 1 nodes
    var slow = head
    var fast = head
    var prev: ListNode? = null
    while (fast?.next != null && fast.next?.next != null) {
        prev = slow
        slow = slow?.next
        fast = fast.next?.next
    }
    prev?.next = slow?.next
    return head
}
```