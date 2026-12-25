# CNAP · Interface prototype

Static HTML, CSS and JavaScript mockups for a discussion board. Explore the feed, tags, search, post editor and profile without starting Flask.

Run from the repository root with Python 3.

```sh
python -m http.server 8080 --bind 127.0.0.1
```

Open [the home feed](http://127.0.0.1:8080/home/home.html) and follow **Read more** to the post view. Serve the root so absolute navigation links work. Some controls are placeholders and form changes do not persist.

Shared navigation lives in [components](components). Page-specific styles live beside each HTML file. For account and database logic see [CNAP-FinalProject](https://github.com/che0124/CNAP-FinalProject).
