# Git commits

- Match the existing `git log` style: one-line subject, sentence case, imperative,
  under ~60 chars, ending with a period. Never use `feat:` / `fix:` / `chore:` prefixes.
- Most commits should be the subject line and nothing else. Only add a body when the
  reason for the change isn't evident from the subject plus the diff.
- When a body is warranted, write bullet points, never prose paragraphs. One short
  bullet per discrete change.
- Don't restate the subject, don't add `Summary:` / `Changes made:` headings, and don't
  describe what the diff already shows. Bullets explain *why*, not *what*.
- In kestrel, only push to `origin/main` with `git push origin main`, after merging into
  local `main`. Other branches can go to origin as themselves. Ask before every push.

# Comments

- Use active voice, never passive.
- Explain what the code does, not the process we took to get there.

# Tailnets

- This Mac runs tailmix, which keeps it on the Kestrel and PrettyData tailnets at once.
  Never start, connect or switch the Tailscale app or its CLI: it fights tailmix over
  routes and DNS.
- Check the tailnets with `tailmix status`. Reach machines by name, never by `100.x`
  address.
