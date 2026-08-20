<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BlogSpace - Blogging Platform</title>
    <link rel="stylesheet" href="style.css">
    <style>
        /* ================================
   BlogSpace - Main CSS
   ================================ */

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: Arial, Helvetica, sans-serif;
            background: #f5f6f8;
            color: #222;
            line-height: 1.5;
        }

        body.modal-open {
            overflow: hidden;
        }

        button,
        input,
        textarea,
        select {
            font: inherit;
        }

        button {
            cursor: pointer;
        }

        img {
            max-width: 100%;
            display: block;
        }


        /* ================================
   Navbar
   ================================ */

        .navbar {
            height: 65px;
            background: #ffffff;
            border-bottom: 1px solid #e4e4e4;

            display: flex;
            align-items: center;
            justify-content: space-between;

            padding: 0 6%;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .logo {
            font-size: 24px;
            font-weight: 700;
            color: #e63946;
        }

        .navbar nav {
            display: flex;
            gap: 30px;
        }

        .navbar nav a {
            text-decoration: none;
            color: #555;
            font-size: 15px;
            transition: 0.2s;
        }

        .navbar nav a:hover {
            color: #e63946;
        }

        .nav-user {
            display: flex;
            align-items: center;
            gap: 10px;
            font-weight: 600;
        }

        .nav-user img {
            width: 36px;
            height: 36px;
            border-radius: 50%;
            object-fit: cover;
        }


        /* ================================
   Main Layout
   ================================ */

        .container {
            width: 90%;
            max-width: 1250px;
            margin: 30px auto;

            display: grid;
            grid-template-columns: 210px minmax(400px, 1fr) 280px;
            gap: 25px;

            align-items: start;
        }


        /* ================================
   Left Sidebar
   ================================ */

        .sidebar {
            position: sticky;
            top: 95px;
        }

        .sidebar-menu {
            background: #fff;
            border-radius: 12px;
            padding: 12px;
            border: 1px solid #e7e7e7;
        }

        .sidebar-menu a {
            display: block;
            text-decoration: none;
            color: #555;

            padding: 12px;
            border-radius: 8px;

            margin-bottom: 4px;
            transition: 0.2s;
        }

        .sidebar-menu a:hover,
        .sidebar-menu a.active {
            background: #fff0f1;
            color: #e63946;
        }

        .create-btn {
            width: 100%;
            border: none;
            background: #e63946;
            color: white;

            padding: 13px;
            margin-top: 15px;

            border-radius: 8px;
            font-weight: 600;

            transition: 0.2s;
        }

        .create-btn:hover {
            background: #c92f3b;
            transform: translateY(-1px);
        }


        /* ================================
   Feed
   ================================ */

        .feed {
            min-width: 0;
        }

        .feed-header {
            display: flex;
            align-items: center;
            justify-content: space-between;

            margin-bottom: 18px;
        }

        .feed-header h1 {
            font-size: 25px;
        }

        .feed-header select {
            border: 1px solid #ddd;
            background: white;

            padding: 8px 12px;
            border-radius: 7px;

            outline: none;
        }


        /* ================================
   Create Post Box
   ================================ */

        .create-post {
            background: #fff;
            border: 1px solid #e5e5e5;
            border-radius: 12px;

            padding: 18px;
            margin-bottom: 20px;
        }

        .create-post .user-info {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .create-post .user-info img {
            width: 42px;
            height: 42px;
            border-radius: 50%;
            object-fit: cover;
        }

        .create-post .user-info span {
            color: #888;
        }

        .create-post>button {
            width: 100%;
            text-align: left;

            background: #f5f5f5;
            border: none;

            padding: 12px 15px;
            margin-top: 15px;

            border-radius: 8px;
            color: #777;

            transition: 0.2s;
        }

        .create-post>button:hover {
            background: #eeeeee;
        }


        /* ================================
   Post
   ================================ */

        .post {
            background: #fff;
            border: 1px solid #e5e5e5;

            border-radius: 12px;
            padding: 20px;

            margin-bottom: 20px;
        }

        .post-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .user-info {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .user-info img {
            width: 44px;
            height: 44px;

            border-radius: 50%;
            object-fit: cover;
        }

        .user-info h3 {
            font-size: 15px;
        }

        .user-info small {
            color: #888;
        }

        .more-btn {
            border: none;
            background: transparent;

            color: #777;
            font-size: 18px;
        }


        /* ================================
   Post Content
   ================================ */

        .post-content {
            margin-top: 18px;
        }

        .post-content h2 {
            font-size: 20px;
            margin-bottom: 8px;
        }

        .post-content p {
            color: #555;
            font-size: 15px;
        }

        .post-content>img {
            width: 100%;
            max-height: 400px;

            object-fit: cover;

            border-radius: 10px;
            margin-top: 15px;
        }


        /* ================================
   Post Actions
   ================================ */

        .post-actions {
            display: flex;
            gap: 25px;

            margin-top: 18px;
            padding-top: 12px;

            border-top: 1px solid #eee;
        }

        .post-actions button {
            border: none;
            background: transparent;

            color: #666;
            font-size: 14px;

            transition: 0.2s;
        }

        .post-actions button:hover {
            color: #e63946;
        }

        .like-btn.liked {
            color: #e63946;
        }


        /* ================================
   Comments
   ================================ */

        .comments {
            margin-top: 15px;
        }

        .comment {
            display: flex;
            gap: 10px;

            padding: 10px 0;
        }

        .comment img {
            width: 34px;
            height: 34px;

            border-radius: 50%;
            object-fit: cover;
        }

        .comment p {
            font-size: 13px;
            color: #555;
        }

        .comment-form {
            display: flex;
            gap: 8px;

            margin-top: 10px;
        }

        .comment-form input {
            flex: 1;

            border: 1px solid #ddd;
            border-radius: 7px;

            padding: 9px 12px;
            outline: none;
        }

        .comment-form input:focus {
            border-color: #e63946;
        }

        .comment-form button {
            border: none;
            background: #e63946;
            color: white;

            padding: 0 15px;
            border-radius: 7px;
        }


        /* ================================
   Follow Button
   ================================ */

        .follow-btn {
            border: 1px solid #e63946;
            background: white;

            color: #e63946;

            padding: 7px 14px;
            border-radius: 7px;

            font-size: 13px;
        }

        .follow-btn:hover,
        .follow-btn.following {
            background: #e63946;
            color: white;
        }


        /* ================================
   Right Sidebar
   ================================ */

        .right-sidebar {
            position: sticky;
            top: 95px;
        }

        .profile-card,
        .suggestions {
            background: white;

            border: 1px solid #e5e5e5;
            border-radius: 12px;

            padding: 20px;
            margin-bottom: 20px;
        }

        .profile-picture {
            width: 80px;
            height: 80px;

            border-radius: 50%;
            object-fit: cover;

            margin: 0 auto 12px;
        }

        .profile-card h2 {
            text-align: center;
            font-size: 19px;
        }

        .username {
            text-align: center;
            color: #999;
            font-size: 13px;
        }

        .bio {
            text-align: center;
            color: #555;

            margin: 12px 0 18px;
            font-size: 14px;
        }

        .profile-stats {
            display: flex;
            justify-content: space-between;

            text-align: center;
            border-top: 1px solid #eee;
            border-bottom: 1px solid #eee;

            padding: 14px 0;
        }

        .profile-stats div {
            display: flex;
            flex-direction: column;
        }

        .profile-stats strong {
            font-size: 16px;
        }

        .profile-stats span {
            color: #888;
            font-size: 11px;
        }

        .edit-profile-btn {
            width: 100%;

            margin-top: 15px;
            padding: 9px;

            border: 1px solid #ddd;
            background: white;

            border-radius: 7px;
        }

        .edit-profile-btn:hover {
            background: #f5f5f5;
        }


        /* ================================
   Suggestions
   ================================ */

        .suggestions h3 {
            margin-bottom: 15px;
        }

        .suggestion-user {
            display: flex;
            align-items: center;
            gap: 9px;

            margin-bottom: 15px;
        }

        .suggestion-user img {
            width: 38px;
            height: 38px;

            border-radius: 50%;
            object-fit: cover;
        }

        .suggestion-user div {
            flex: 1;
        }

        .suggestion-user strong,
        .suggestion-user small {
            display: block;
        }

        .suggestion-user strong {
            font-size: 13px;
        }

        .suggestion-user small {
            color: #999;
            font-size: 11px;
        }


        /* ================================
   Modal
   ================================ */

        .modal {
            display: none;

            position: fixed;
            inset: 0;

            background: rgba(0, 0, 0, 0.55);

            z-index: 1000;

            align-items: center;
            justify-content: center;

            padding: 20px;
        }

        .modal.show {
            display: flex;
        }

        .modal-content {
            background: white;

            width: 100%;
            max-width: 600px;

            border-radius: 12px;
            padding: 22px;

            max-height: 90vh;
            overflow-y: auto;

            animation: modalOpen 0.2s ease;
        }

        @keyframes modalOpen {
            from {
                opacity: 0;
                transform: translateY(-15px);
            }

            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;

            margin-bottom: 20px;
        }

        .close-btn {
            border: none;
            background: transparent;

            font-size: 25px;
            color: #666;
        }


        /* ================================
   Editor
   ================================ */

        #postTitle {
            width: 100%;

            padding: 12px;

            border: 1px solid #ddd;
            border-radius: 7px;

            outline: none;
            margin-bottom: 12px;
        }

        .editor-toolbar {
            display: flex;
            gap: 5px;

            padding: 8px;

            background: #f5f5f5;
            border: 1px solid #ddd;

            border-radius: 7px 7px 0 0;
        }

        .editor-toolbar button {
            border: none;
            background: white;

            padding: 6px 10px;
            border-radius: 5px;
        }

        .editor-toolbar button:hover {
            background: #e9e9e9;
        }

        .editor {
            min-height: 180px;

            padding: 15px;

            border: 1px solid #ddd;
            border-top: none;

            outline: none;

            margin-bottom: 15px;
        }

        .editor:empty::before {
            content: attr(data-placeholder);
            color: #999;
        }

        #postImage {
            margin-bottom: 15px;
        }

        .publish-btn,
        .save-btn {
            width: 100%;

            padding: 11px;

            border: none;
            border-radius: 7px;

            background: #e63946;
            color: white;

            font-weight: 600;
        }

        .publish-btn:hover,
        .save-btn:hover {
            background: #c92f3b;
        }


        /* ================================
   Profile Form
   ================================ */

        #profileForm label {
            display: block;

            margin: 12px 0 6px;

            font-size: 14px;
            font-weight: 600;
        }

        #profileForm input,
        #profileForm textarea {
            width: 100%;

            border: 1px solid #ddd;
            border-radius: 7px;

            padding: 10px;

            outline: none;
        }

        #profileForm textarea {
            resize: vertical;
        }


        /* ================================
   Toast
   ================================ */

        .toast {
            position: fixed;

            bottom: 25px;
            left: 50%;

            transform: translate(-50%, 100px);

            background: #222;
            color: white;

            padding: 12px 20px;

            border-radius: 7px;

            font-size: 14px;

            opacity: 0;
            transition: 0.3s;

            z-index: 2000;
        }

        .toast.show {
            opacity: 1;
            transform: translate(-50%, 0);
        }


        /* ================================
   Responsive Design
   ================================ */

        @media (max-width: 1000px) {

            .container {
                grid-template-columns: 180px minmax(400px, 1fr);
            }

            .right-sidebar {
                display: none;
            }

        }


        @media (max-width: 700px) {

            .navbar {
                padding: 0 20px;
            }

            .navbar nav {
                display: none;
            }

            .container {
                width: 94%;
                grid-template-columns: 1fr;
                margin-top: 20px;
            }

            .sidebar {
                position: static;
            }

            .sidebar-menu {
                display: flex;
                overflow-x: auto;
                gap: 5px;
            }

            .sidebar-menu a {
                white-space: nowrap;
                margin: 0;
            }

            .create-btn {
                margin-top: 10px;
            }

            .post {
                padding: 15px;
            }

            .feed-header h1 {
                font-size: 21px;
            }

        }


        @media (max-width: 480px) {

            .nav-user span {
                display: none;
            }

            .post-actions {
                gap: 15px;
            }

            .post-actions button {
                font-size: 13px;
            }

            .modal-content {
                padding: 17px;
            }

            .comment-form {
                flex-direction: column;
            }

            .comment-form button {
                padding: 9px;
            }

        }
    </style>
    <script>
       <script>

    // -----------------------------
    // Modal Functions
    // -----------------------------

    var postModal = document.getElementById("postModal");
    var profileModal = document.getElementById("profileModal");

    document.getElementById("createPostBtn").onclick = function () {
        postModal.style.display = "flex";
    };

    document.getElementById("openEditor").onclick = function () {
        postModal.style.display = "flex";
    };

    document.getElementById("closePostModal").onclick = function () {
        postModal.style.display = "none";
    };

    document.getElementById("editProfileBtn").onclick = function () {
        profileModal.style.display = "flex";
    };

    document.getElementById("closeProfileModal").onclick = function () {
        profileModal.style.display = "none";
    };


    // -----------------------------
    // Like Button
    // -----------------------------

    var likeButtons = document.querySelectorAll(".like-btn");

    likeButtons.forEach(function (button) {

        button.onclick = function () {

            var count = button.querySelector(".like-count");
            var number = parseInt(count.innerText);

            if (button.classList.contains("liked")) {

                number--;
                button.classList.remove("liked");

            } else {

                number++;
                button.classList.add("liked");

            }

            count.innerText = number;
        };

    });


    // -----------------------------
    // Follow Button
    // -----------------------------

    var followButtons = document.querySelectorAll(".follow-btn");

    followButtons.forEach(function (button) {

        button.onclick = function () {

            if (button.innerText === "Follow") {

                button.innerText = "Following";
                button.classList.add("following");

            } else {

                button.innerText = "Follow";
                button.classList.remove("following");

            }

        };

    });


    // -----------------------------
    // Create Post
    // -----------------------------

    document.getElementById("postForm").onsubmit = function (event) {

        event.preventDefault();

        var title = document.getElementById("postTitle").value;
        var text = document.getElementById("postEditor").innerText;

        if (title.trim() === "" || text.trim() === "") {

            alert("Please fill the post first.");
            return;

        }


        var newPost = document.createElement("article");

        newPost.className = "post";

        newPost.innerHTML = `
            
            <div class="post-header">

                <div class="user-info">

                    <img src="assets/profile.jpg" alt="Profile">

                    <div>
                        <h3>Aditya Raj</h3>
                        <small>@adityaraj · Just now</small>
                    </div>

                </div>

                <button class="more-btn">•••</button>

            </div>


            <div class="post-content">

                <h2>${title}</h2>

                <p>${text}</p>

            </div>


            <div class="post-actions">

                <button class="like-btn">
                    ♡ <span class="like-count">0</span>
                </button>

                <button class="comment-btn">
                    💬 <span>0</span>
                </button>

                <button class="share-btn">
                    ↗ Share
                </button>

            </div>

        `;


        var createBox = document.querySelector(".create-post");

        createBox.after(newPost);


        // Make like button work for new post
        var newLikeButton = newPost.querySelector(".like-btn");

        newLikeButton.onclick = function () {

            var count = newPost.querySelector(".like-count");
            var number = parseInt(count.innerText);

            if (newLikeButton.classList.contains("liked")) {

                number--;
                newLikeButton.classList.remove("liked");

            } else {

                number++;
                newLikeButton.classList.add("liked");

            }

            count.innerText = number;

        };


        // Clear form
        document.getElementById("postTitle").value = "";
        document.getElementById("postEditor").innerHTML = "";

        postModal.style.display = "none";

        alert("Post created!");

    };


    // -----------------------------
    // Edit Profile
    // -----------------------------

    document.getElementById("profileForm").onsubmit = function (event) {

        event.preventDefault();

        var name = document.getElementById("profileName").value;
        var bio = document.getElementById("profileBio").value;


        if (name.trim() === "") {

            alert("Please enter your name.");
            return;

        }


        document.querySelector(".profile-card h2").innerText = name;

        document.querySelector(".profile-card .bio").innerText = bio;

        profileModal.style.display = "none";

        alert("Profile updated!");

    };


    // -----------------------------
    // Comment System
    // -----------------------------

    var commentForms = document.querySelectorAll(".comment-form");

    commentForms.forEach(function (form) {

        form.onsubmit = function (event) {

            event.preventDefault();

            var input = form.querySelector("input");

            if (input.value.trim() === "") {
                return;
            }


            var comment = document.createElement("div");

            comment.className = "comment";

            comment.innerHTML = `
                
                <img src="assets/profile.jpg" alt="Profile">

                <div>
                    <strong>Aditya Raj</strong>
                    <p>${input.value}</p>
                </div>

            `;


            form.before(comment);

            input.value = "";

        };

    });


    // -----------------------------
    // Rich Text Editor
    // -----------------------------

    var editorButtons =
        document.querySelectorAll(".editor-toolbar button");


    editorButtons.forEach(function (button) {

        button.onclick = function () {

            var command =
                button.getAttribute("data-command");

            document.execCommand(command);

            document.getElementById(
                "postEditor"
            ).focus();

        };

    });


    // -----------------------------
    // Feed Filter
    // -----------------------------

    document.getElementById("feedFilter").onchange = function () {

        var selected = this.value;

        var posts = document.querySelectorAll(".post");

        posts.forEach(function (post) {

            if (selected === "latest") {

                post.style.display = "block";

            } else {

                var followButton =
                    post.querySelector(".follow-btn");

                if (followButton) {
                    post.style.display = "none";
                } else {
                    post.style.display = "block";
                }

            }

        });

    };

</script>
    </script>
</head>

<body>

    <!-- Navbar -->
    <header class="navbar">
        <div class="logo">BlogSpace</div>

        <nav>
            <a href="#home">Home</a>
            <a href="#explore">Explore</a>
            <a href="#profile">Profile</a>
        </nav>

        <div class="nav-user">
            <img src="assets/profile.jpg" alt="Profile">
            <span>Aditya</span>
        </div>
    </header>


    <main class="container">

        <!-- Left Sidebar -->
        <aside class="sidebar">

            <div class="sidebar-menu">
                <a href="#home" class="active">🏠 Home</a>
                <a href="#following">👥 Following</a>
                <a href="#liked">❤️ Liked Posts</a>
                <a href="#profile">👤 My Profile</a>
            </div>

            <button class="create-btn" id="createPostBtn">
                + Create Post
            </button>

        </aside>


        <!-- Main Feed -->
        <section class="feed" id="home">

            <div class="feed-header">
                <h1>Latest Posts</h1>

                <select id="feedFilter">
                    <option value="latest">Latest</option>
                    <option value="following">Following</option>
                </select>
            </div>


            <!-- Create Post -->
            <div class="create-post" id="createPostBox">

                <div class="user-info">
                    <img src="assets/profile.jpg" alt="Your profile">
                    <span>What's on your mind?</span>
                </div>

                <button id="openEditor">Create a post</button>

            </div>


            <!-- Post 1 -->
            <article class="post" data-post-id="1">

                <div class="post-header">

                    <div class="user-info">
                        <img src="assets/user1.jpg" alt="Rahul">
                        <div>
                            <h3>Rahul Sharma</h3>
                            <small>@rahul · 2 hours ago</small>
                        </div>
                    </div>

                    <button class="more-btn">•••</button>

                </div>


                <div class="post-content">

                    <h2>My First Week at College</h2>

                    <p>
                        College has been a completely new experience for me.
                        From meeting new people to exploring different clubs,
                        every day has something new to offer.
                    </p>

                    <img src="assets/college.jpg" alt="College campus">

                </div>


                <div class="post-actions">

                    <button class="like-btn">
                        ♡ <span class="like-count">24</span>
                    </button>

                    <button class="comment-btn">
                        💬 <span>6</span>
                    </button>

                    <button class="share-btn">
                        ↗ Share
                    </button>

                </div>


                <!-- Comments -->
                <div class="comments">

                    <div class="comment">
                        <img src="assets/user2.jpg" alt="User">
                        <div>
                            <strong>Arjun</strong>
                            <p>Great post! College really is a different experience.</p>
                        </div>
                    </div>

                    <form class="comment-form">
                        <input type="text" placeholder="Write a comment..." aria-label="Write a comment">
                        <button type="submit">Post</button>
                    </form>

                </div>

            </article>


            <!-- Post 2 -->
            <article class="post" data-post-id="2">

                <div class="post-header">

                    <div class="user-info">
                        <img src="assets/user3.jpg" alt="Priya">

                        <div>
                            <h3>Priya Singh</h3>
                            <small>@priya · 5 hours ago</small>
                        </div>
                    </div>

                    <button class="follow-btn">
                        Follow
                    </button>

                </div>


                <div class="post-content">

                    <h2>Why I Started Blogging</h2>

                    <p>
                        Writing has always been a way for me to share ideas
                        and experiences. I started blogging to connect with
                        people who have similar interests.
                    </p>

                </div>


                <div class="post-actions">

                    <button class="like-btn">
                        ♡ <span class="like-count">41</span>
                    </button>

                    <button class="comment-btn">
                        💬 <span>9</span>
                    </button>

                    <button class="share-btn">
                        ↗ Share
                    </button>

                </div>

            </article>

        </section>


        <!-- Right Sidebar -->
        <aside class="right-sidebar">

            <!-- Profile Card -->
            <div class="profile-card" id="profile">

                <img src="assets/profile.jpg" alt="Aditya's profile" class="profile-picture">

                <h2>Aditya Raj</h2>

                <p class="username">@adityaraj</p>

                <p class="bio">
                    Student | Developer | Exploring technology
                </p>

                <div class="profile-stats">

                    <div>
                        <strong>18</strong>
                        <span>Posts</span>
                    </div>

                    <div>
                        <strong>256</strong>
                        <span>Followers</span>
                    </div>

                    <div>
                        <strong>184</strong>
                        <span>Following</span>
                    </div>

                </div>

                <button class="edit-profile-btn" id="editProfileBtn">
                    Edit Profile
                </button>

            </div>


            <!-- Suggested Users -->
            <div class="suggestions">

                <h3>Who to follow</h3>

                <div class="suggestion-user">

                    <img src="assets/user4.jpg" alt="User">

                    <div>
                        <strong>Rohan Kumar</strong>
                        <small>@rohan</small>
                    </div>

                    <button class="follow-btn">Follow</button>

                </div>


                <div class="suggestion-user">

                    <img src="assets/user5.jpg" alt="User">

                    <div>
                        <strong>Ananya Das</strong>
                        <small>@ananya</small>
                    </div>

                    <button class="follow-btn">Follow</button>

                </div>

            </div>

        </aside>

    </main>


    <!-- Create Post Modal -->
    <div class="modal" id="postModal">

        <div class="modal-content">

            <div class="modal-header">
                <h2>Create Post</h2>
                <button class="close-btn" id="closePostModal">
                    &times;
                </button>
            </div>

            <form id="postForm">

                <input type="text" id="postTitle" placeholder="Post title">

                <div class="editor-toolbar">

                    <button type="button" data-command="bold">
                        <b>B</b>
                    </button>

                    <button type="button" data-command="italic">
                        <i>I</i>
                    </button>

                    <button type="button" data-command="underline">
                        <u>U</u>
                    </button>

                    <button type="button" data-command="insertUnorderedList">
                        List
                    </button>

                </div>

                <div class="editor" id="postEditor" contenteditable="true" data-placeholder="Write something...">
                </div>

                <input type="file" id="postImage" accept="image/*">

                <button type="submit" class="publish-btn">
                    Publish Post
                </button>

            </form>

        </div>

    </div>


    <!-- Edit Profile Modal -->
    <div class="modal" id="profileModal">

        <div class="modal-content">

            <div class="modal-header">

                <h2>Edit Profile</h2>

                <button class="close-btn" id="closeProfileModal">
                    &times;
                </button>

            </div>

            <form id="profileForm">

                <label for="profileName">Name</label>
                <input type="text" id="profileName" value="Aditya Raj">

                <label for="profileBio">Bio</label>
                <textarea id="profileBio" rows="4">Student | Developer | Exploring technology</textarea>

                <label for="profileImage">Profile Picture</label>
                <input type="file" id="profileImage" accept="image/*">

                <button type="submit" class="save-btn">
                    Save Changes
                </button>

            </form>

        </div>

    </div>


    <!-- Toast Notification -->
    <div class="toast" id="toast">
        Post published successfully!
    </div>


    <script src="script.js"></script>

</body>

</html>
