# Getting Started with GitHub Copilot

<img src="https://octodex.github.com/images/Professortocat_v2.png" align="right" height="200px" />

Hey vinaykagi1!

Mona here. I'm done preparing your exercise. Hope you enjoy! 💚

### Running the API 🚀

The back-end is a [FastAPI](https://fastapi.tiangolo.com/) app located in
`src/app.py`. To start the server use:

```bash
# from the workspace root
pip install -r requirements.txt
python -m src.app
```

By default it listens on port `8000`, but in cloud environments such as
Codespaces the platform may set a different port (e.g. `8080`). The code
reads the `PORT` environment variable so it will adapt automatically.

Once running you can preview the frontend at
`http://localhost:8000/` (or the forwarded port). The root path now directly
serves the static `index.html`, making the GitHub.dev preview link work
without generating a redirect.

Remember, it's self-paced so feel free to take a break! ☕️


