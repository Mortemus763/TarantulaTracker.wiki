```javascript
{
   users: {
      1: {
         id: 1,
         username: "DemoUser",
         email: "demo@tarantulatracker.io"
      },
   },
   tarantulas: {
      1: {
         id: 1,
         name: "Brachypelma Smithi",
         species: "Mexican Red Knee",
         age: 3,
         description: "A beautiful and docile tarantula."
      },
      2: {
         id: 2,
         name: "Chromatopelma cyaneopubescens",
         species: "Green Bottle Blue",
         age: 2,
         description: "Vibrant colors and web-heavy behavior."
      },
   },
   forums: {
      1: {
         id: 1,
         title: "Best Beginner Tarantulas",
         content: "Looking for recommendations on beginner-friendly tarantulas.",
         user_id: 1,
         tag_ids: [1, 2],
         created_at: "2025-02-20T10:00:00Z"
      },
      2: {
         id: 2,
         title: "Tarantula Feeding Schedule",
         content: "How often do you feed your tarantulas?",
         user_id: 2,
         tag_ids: [3],
         created_at: "2025-02-21T12:00:00Z"
      },
   },
   tags: {
      1: { id: 1, name: "Beginner" },
      2: { id: 2, name: "Care Tips" },
      3: { id: 3, name: "Feeding" }
   },
   favorites: {
      1: {
         id: 1,
         user_id: 1,
         tarantula_id: 2
      },
      2: {
         id: 2,
         user_id: 1,
         tarantula_id: 1
      },
   },
   session: {
      user: {
         id: 1,
         name: "DemoUser"
      }
   },
   errors: [
      "Unauthorized",
      "Incorrect username/password combination",
      "Tarantula name must be at least 3 characters long"
   ]
}

```