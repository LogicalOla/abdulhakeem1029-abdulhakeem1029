# Updating the portfolio gallery

The public website is read-only. Gallery content is maintained directly in this GitHub repository.

## Add a photograph
1. Open the repository's `uploads/` folder (create it if it does not exist).
2. Choose **Add file → Upload files** and upload a JPG, PNG, or WebP image.
3. Commit the upload to the `main` branch.
4. Copy the image path, for example `uploads/ceiling-project.jpg`.

## Add or update a gallery entry
1. Open `content/catalogue.json` and choose **Edit**.
2. Add an object inside the `items` array, separated from the previous object by a comma:

```json
{
  "id": "unique-entry-id",
  "category": "decor",
  "title": "POP ceiling installation",
  "description": "A short description of the completed work.",
  "date": "December 2026",
  "image": "/uploads/ceiling-project.jpg"
}
```

Use `decor` for Just Decor, `eggs` for JUST Eggs, or `research` for Engineering & Research. Each `id` must be unique. Use an empty string for `image` if there is no photograph. Keep the JSON valid, then commit the change to `main`.

## Publish
The Netlify site is currently using a manual Drop deployment. GitHub commits alone will not update the live website until the Netlify project is connected to this repository (or a new manual deploy is uploaded). After Git-based deployment is connected, commits to `main` can publish automatically.

**Security:** Do not put passwords, access tokens, API keys, or other secrets in this repository or in `catalogue.json`. The public website only displays gallery content; visitors cannot publish changes.
