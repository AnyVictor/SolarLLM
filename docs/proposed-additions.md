# Proposed additions

A short list of things we could add or work on next. Nothing here is decided. Pick one, open a branch, and tick it off.

## Open questions in the current README

- [ ] **Power or stored energy?** The Components table says the queue is released when solar *power* is sufficient. Flow 2 and user story 3 say *stored energy* reaches the threshold. Which one is it, and what is the threshold (W or kWh)?
- [ ] **IP addresses in the database.** Do we need them? Storing them conflicts a bit with user story 2 (privacy).
- [ ] **Sign-in.** User story 1 needs a CODE login, but there is no auth component yet (for example, SSO with the code.berlin Google account).
- [ ] **Banner notification.** User story 3 pushes a banner to the user. Which part sends it (WebSocket, SSE, polling)?
- [ ] **Error or queue?** User story 2b shows an error when the model is unavailable, but low power means the prompt is queued. When does the user see which?

## Docs we could add

- [ ] `docs/glossary.md`: one name per thing (server / backend server / orchestrator)
- [ ] `adr/technology-stack.md`: queue, LLM runtime, broker, backend framework, and why
- [ ] `adr/interfaces.md`: each connection with who starts it, protocol, payload, and what happens when it fails
- [ ] `adr/queue-release-policy.md`: threshold, hysteresis, switching to a smaller model, queue timeout
- [ ] `adr/availability.md`: broker goes silent, GPU server start-up when the sun is back
- [ ] `adr/gdpr-logging.md`: prompt retention, what we log, what we never log (prompt content)
- [ ] OpenDTU MQTT topics we use (e.g. `[serial]/0/power`, `[serial]/status/producing`)
- [ ] Sequence diagram: prompt sent while power is low, then queued, released, and banner shown
- [ ] C4 context + container diagrams
- [ ] Stakeholder table: students, CODE IT, facilities, lecturers, model licensors

## Small cleanups

- [ ] Remove the test text in `index.html`
