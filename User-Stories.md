# **User Stories for Tarantula Tracker**

## **Users**

### **Sign Up**
As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
- When I'm on the `/signup` page:
  - I should be able to enter my email, username, and preferred password on a clearly laid-out form.
  - I should be automatically logged in upon successful sign-up.
- **So that** I can seamlessly access the site's functionality.
- When I enter invalid data on the sign-up form:
  - I should receive validation messages and see my valid entries repopulated (except my password).
- **So that** I can try again without re-entering valid data.

---

### **Log In**
As a registered and unauthorized user, I want to be able to log in to the website via a login form.
- When I'm on the `/login` page:
  - I should be able to enter my email and password in a clearly laid-out form.
  - I should be logged in upon successful completion of the login form.
- **So that** I can seamlessly access the site's functionality.
- When I enter invalid data on the login form:
  - I should receive validation messages and see my valid entries repopulated (except my password).
- **So that** I can try again without re-entering valid data.

---

### **Demo User**
As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the `/signup` and `/login` pages to allow me to explore the site as a guest without signing up or logging in.
- When I'm on either the `/signup` or `/login` pages:
  - I can click on a **Demo User** button to log me in as a guest user.
- **So that** I can test the site's features and functionality without needing to create an account.

---

### **Log Out**
As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
- While on any page of the site:
  - I should be able to log out and be redirected to the homepage displaying general tarantula care information.
- **So that** I can easily log out to keep my information secure.

---

## **Tarantula Collection**

### **Create Tarantulas**
As a logged-in user, I want to be able to add new tarantulas to my collection.
- When I'm on the `/tarantulas/new` page:
  - I should be able to enter the tarantula’s name, species, age, and description.
  - I should see my new tarantula added to my collection upon successful submission.
- **So that** I can keep track of my tarantulas and their details.

---

### **View Tarantula Collection**
As a logged-in user, I want to view all my tarantulas in one place.
- When I'm on the `/tarantulas` page:
  - I should see a list of all the tarantulas I own.
  - I should be able to click on a tarantula to view its full details.
- **So that** I can easily access and manage my collection.

---

### **Edit Tarantula Details**
As a logged-in user, I want to be able to update my tarantulas' information.
- When I'm on the `/tarantulas/:id` page:
  - I should be able to click an **Edit** button to update the tarantula’s name, species, age, or description.
- **So that** I can ensure my collection stays up to date.

---

### **Delete a Tarantula**
As a logged-in user, I want to be able to remove a tarantula from my collection.
- When I'm on the `/tarantulas/:id` page:
  - I should be able to click a **Delete** button to permanently remove the tarantula from my collection.
- **So that** I can keep my collection relevant and up to date.

---

## **Forum Discussions**

### **Create Forum Posts**
As a logged-in user, I want to be able to start discussions about tarantula care and related topics.
- When I'm on the `/forums/new` page:
  - I should be able to create a forum post with a title and content.
- **So that** I can share knowledge and engage with the community.

---

### **View Forum Posts**
As a user, I want to browse discussions related to tarantulas.
- When I'm on the `/forums` page:
  - I should see a list of all forum posts.
  - I should be able to click on a post to read its full content and replies.
- **So that** I can stay informed and participate in discussions.

---

### **Reply to Forum Posts**
As a logged-in user, I want to respond to discussions.
- When I'm on a `/forums/:id` page:
  - I should be able to add a reply to an existing discussion.
- **So that** I can contribute to the community and share my knowledge.

---

### **Edit and Delete Forum Posts**
As a logged-in user, I want to manage my forum posts.
- When I'm on a `/forums/:id` page:
  - I should be able to edit or delete my own posts.
- **So that** I can keep my contributions relevant and accurate.

---

## **Tags for Forums**

### **Create and Manage Tags**
As a logged-in user, I want to categorize my forum posts with tags.
- When creating a post:
  - I should be able to assign one or more tags.
- When viewing a post:
  - I should see the associated tags.
- **So that** I can categorize discussions for better navigation.

---

## **Favorites**

### **Add a Tarantula to Favorites**
As a logged-in user, I want to save my favorite tarantulas.
- When viewing a tarantula’s page:
  - I should be able to click a **Favorite** button to save it to my list.
- **So that** I can quickly access my preferred tarantulas.

---

## **Task Reminders (Bonus Feature)**

### **Create and Manage Reminders**
As a logged-in user, I want to receive reminders for feeding or watering my tarantula.
- When I'm on the `/tasks` page:
  - I should be able to set recurring reminders for feeding or hydration.
- **So that** I never forget to take care of my tarantulas.

---

### **Mark a Task as Completed**
As a logged-in user, I want to complete tasks and have them auto-reset.
- When I mark a task as done:
  - The system should reset the task based on its frequency.
- **So that** I can maintain an accurate and effortless care schedule.

---

## **📌 Notes**
- All actions requiring modification (create, edit, delete) should only be available to the logged-in user.
- Validation should be provided for all form inputs.
- Navigation should be intuitive and clear.

