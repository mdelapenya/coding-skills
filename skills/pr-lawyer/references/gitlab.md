# GitLab

Platform-specific commands for responding to merge request review comments on GitLab.

## Detect

The repository uses GitLab if `git remote -v` shows `gitlab.com` URLs.

## Fetch unresolved discussion threads

```bash
glab api projects/<project-id>/merge_requests/<iid>/discussions \
  --jq '[.[] | select(.resolved == false) | {id, notes: [.notes[] | {id, body, author: .author.username, resolvable, resolved}]}]'
```

To get note permalinks, construct them from the MR web URL:
```
https://gitlab.com/<namespace>/<repo>/-/merge_requests/<iid>#note_<note-id>
```

Use these links when replying to reference the original comment.

Where `<project-id>` is the URL-encoded `namespace/repo` (e.g. `org%2Frepo`).

## Fetch MR diff for context

```bash
glab mr diff <iid>
```

## Reply to a discussion thread

```bash
glab api projects/<project-id>/merge_requests/<iid>/discussions/<discussion-id>/notes \
  --method POST \
  --field body="<reply>"
```

## File the follow-up issue for deferred comments

Where `<project-id>` is the URL-encoded `--issue-repo` value, or the MR's own project by default.

```bash
glab api projects/<project-id>/issues \
  --method POST \
  --field title="<title>" \
  --field description="<body>" \
  --jq '.web_url'
```

The printed `web_url` is the link the Defer replies use.

## Append to an existing follow-up issue

```bash
glab api projects/<project-id>/issues/<issue-iid>/notes \
  --method POST \
  --field body="<new entries>"
```

## Resolve a discussion thread

```bash
glab api projects/<project-id>/merge_requests/<iid>/discussions/<discussion-id> \
  --method PUT \
  --field resolved=true
```

Resolve a thread after fixing the related code to signal the issue is addressed.
