# Stage 1

## Priority Inbox Design & Algorithm

The priority inbox acts as a filtered, sorted view of the student's notification stream. It highlights critical updates by determining importance based on weight and recency.

### 1. Priority Weight Rules
Each notification category is assigned a weight representing its urgency:
*   **Placement** (Weight = `3`) — High priority (career-critical events)
*   **Result** (Weight = `2`) — Medium priority (academic evaluations)
*   **Event** (Weight = `1`) — Low priority (campus events and coordination)

### 2. Priority Scoring & Sorting
To sort notifications, we evaluate priority primary by weight, and secondary by timestamp recency:
$$\text{Priority}(A) > \text{Priority}(B) \iff \text{Weight}(A) > \text{Weight}(B) \lor \left(\text{Weight}(A) = \text{Weight}(B) \land \text{Timestamp}(A) > \text{Timestamp}(B)\right)$$

In React, this is implemented cleanly inside a comparison hook:
```typescript
const sortPriority = (a: Notification, b: Notification) => {
  const weightA = getCategoryWeight(a.Type);
  const weightB = getCategoryWeight(b.Type);
  
  if (weightA !== weightB) {
    return weightB - weightA; // Sort by category priority descending
  }
  return new Date(b.Timestamp).getTime() - new Date(a.Timestamp).getTime(); // Newer timestamps first
};
```

---

## Maintaining the Top N (10) Efficiently

As new notifications stream into the client in real-time, sorting the entire list on every insertion is computationally inefficient ($O(M \log M)$ where $M$ is the size of the buffer). To keep the inbox highly responsive, we employ a **Bounded Min-Heap (Priority Queue)**.

### The Bounded Min-Heap Approach
1.  **Data Structure**: We maintain a Min-Heap of size $N$ (where $N = 10$). The elements in this heap are ordered so that the root of the heap is always the notification with the **lowest** priority inside the top 10.
2.  **Streaming Insertion Algorithm**:
    *   For each incoming notification:
        *   If the heap size is $< N$, insert the notification ($O(\log N)$).
        *   If the heap size is $= N$, compare the incoming notification's priority with the heap's root element (the minimum priority element in our top 10).
        *   If the new notification has a **higher** priority than the root, we extract the root and insert the new notification ($O(\log N)$).
        *   Otherwise, we discard the incoming notification because it does not fit in the top 10.
3.  **Complexity**:
    *   **Time Complexity**: $O(M \log N)$ where $M$ is the total notifications received, and $N$ is the display limit. For $N=10$, insertion and comparison operations are virtually instantaneous ($O(1)$ in practice).
    *   **Space Complexity**: $O(N)$ auxiliary space, keeping the client-side memory footprint minimal.

---

## Read/Unread Status Management
Because notifications are fetched from a stateless test server, user read/unread status is tracked locally on the client.
*   **State Tracker**: We record viewed notification IDs in a React state backed by a persistent browser `localStorage` set.
*   **Inbox Partitioning**: The Priority Inbox filters out all items matching the read index, satisfying the constraint to show only "unread" items first.
*   **Visual cues**: Unread notifications display a high-contrast category border and a "New" badge, while read notifications in the main history list are faded out with dimmer text to reduce visual clutter.
