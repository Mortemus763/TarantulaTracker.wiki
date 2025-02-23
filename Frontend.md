# **Frontend API Routes for Tarantula Tracker (Nested Structure)**

## **Tarantula Collection**

### **1. Create a Tarantula**
- **Route**: `/tarantulas/new`
- **Description**: Allows logged-in users to add new tarantulas to their collection.
- **Functionality**:
  - Users can provide a name, species, age, and optional description.

---

### **2. View All Tarantulas**
- **Route**: `/tarantulas`
- **Description**: Allows logged-in users to view all tarantulas in their collection.
- **Functionality**:
  - Displays a list of tarantulas with names, species, and ages.

---

### **3. View a Specific Tarantula**
- **Route**: `/tarantulas/:tarantulaId`
- **Description**: Allows logged-in users to view detailed information about a specific tarantula.
- **Functionality**:
  - Displays full details, including species, age, and notes on care.

---

### **4. Edit a Tarantula**
- **Route**: `/tarantulas/:tarantulaId/edit`
- **Description**: Allows logged-in users to edit a tarantula’s details.
- **Functionality**:
  - Users can update the name, species, age, or description.

---

### **5. Delete a Tarantula**
- **Route**: `/tarantulas/:tarantulaId/delete`
- **Description**: Allows logged-in users to delete a tarantula from their collection.
- **Functionality**:
  - Clicking "Delete" removes the tarantula permanently.

---

## **Forum Discussions**

### **1. Create a Forum Post**
- **Route**: `/forums/new`
- **Description**: Allows logged-in users to create new forum posts.
- **Functionality**:
  - Users can provide a title and content to start discussions.

---

### **2. View All Forum Posts**
- **Route**: `/forums`
- **Description**: Allows users to view all forum discussions.
- **Functionality**:
  - Displays a list of all posts with titles and tags.

---

### **3. View a Specific Forum Post**
- **Route**: `/forums/:forumId`
- **Description**: Allows users to view a specific forum discussion.
- **Functionality**:
  - Displays the full post content, along with replies and tags.

---

### **4. Edit a Forum Post**
- **Route**: `/forums/:forumId/edit`
- **Description**: Allows logged-in users to edit their own forum posts.
- **Functionality**:
  - Users can update the title and content of their posts.

---

### **5. Delete a Forum Post**
- **Route**: `/forums/:forumId/delete`
- **Description**: Allows logged-in users to delete their own forum posts.
- **Functionality**:
  - Clicking "Delete" removes the post permanently.

---

## **Tags for Forum Discussions**

### **1. Create a Tag**
- **Route**: `/tags/new`
- **Description**: Allows logged-in users to create new tags for discussions.
- **Functionality**:
  - Users can provide a name for the tag.

---

### **2. View All Tags**
- **Route**: `/tags`
- **Description**: Allows users to view all available tags.
- **Functionality**:
  - Displays a list of tags and the number of posts associated with each tag.

---

### **3. View a Specific Tag**
- **Route**: `/tags/:tagId`
- **Description**: Allows users to view all forum posts associated with a specific tag.
- **Functionality**:
  - Displays posts categorized under the selected tag.

---

### **4. Edit a Tag**
- **Route**: `/tags/:tagId/edit`
- **Description**: Allows logged-in users to edit tag details.
- **Functionality**:
  - Users can update the name of a tag.

---

### **5. Delete a Tag**
- **Route**: `/tags/:tagId/delete`
- **Description**: Allows logged-in users to delete a tag.
- **Functionality**:
  - Clicking "Delete" removes the tag permanently.

---

## **Favorites**

### **1. Add a Tarantula to Favorites**
- **Route**: `/favorites/new`
- **Description**: Allows logged-in users to favorite a tarantula.
- **Functionality**:
  - Users can mark specific tarantulas as favorites for quick access.

---

### **2. View Favorite Tarantulas**
- **Route**: `/favorites`
- **Description**: Allows logged-in users to view their list of favorite tarantulas.
- **Functionality**:
  - Displays a list of favorited tarantulas with quick links to their details.

---

### **3. Remove a Tarantula from Favorites**
- **Route**: `/favorites/:favoriteId/delete`
- **Description**: Allows logged-in users to remove a tarantula from their favorites.
- **Functionality**:
  - Clicking "Remove" removes the tarantula from favorites.

---

## **Task Reminders (Bonus Feature)**

### **1. Create a Reminder**
- **Route**: `/tasks/new`
- **Description**: Allows logged-in users to create reminders for feeding or watering tarantulas.
- **Functionality**:
  - Users can set task names, descriptions, and schedules.

---

### **2. View All Reminders**
- **Route**: `/tasks`
- **Description**: Allows users to view all active reminders.
- **Functionality**:
  - Displays a list of scheduled tasks for each tarantula.

---

### **3. Mark a Task as Completed**
- **Route**: `/tasks/:taskId/complete`
- **Description**: Allows users to mark tasks as done.
- **Functionality**:
  - Completing a task resets the reminder automatically based on the feeding/watering schedule.

---

### **4. Delete a Reminder**
- **Route**: `/tasks/:taskId/delete`
- **Description**: Allows logged-in users to remove a task reminder.
- **Functionality**:
  - Clicking "Delete" removes the reminder permanently.



