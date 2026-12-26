# Notes on a few bugs I found ('apps/server.py', 'apps/serving_manager.py')

## 1. Anyone can hit the admin buttons ('apps/server.py')
Right now,'/trigger_learning', '/models/promote', and '/models/rollback' have no auth and no rate limiting. Anyone who has the URL can roll back the model, wipe the semantic cache, or keep firing 'force: true' training jobs.

Also, 'QueryRequest.query' only checks 'min_length=1' with no 'max_length', so a huge request can chew up memory or blow out the context window.

Simple fix: Put API key/token auth on the admin routes, add rate limiting, and set a 'max_length' cap on 'query'.

---

## 2. Untrusted web text gets mixed straight into the prompt ('apps/server.py')
In 'generate_with_ollama()', the user's question and raw scraped text ('item.text', 'item.url') get dumped into the same user message with no boundaries. The model has no reliable way to tell what's an instruction vs. what's just quoted from a webpage—so a sketchy page can sneak in fake instructions or spoof '[2] Source:' citations.
simple fix: Wrap the retrieved evidence in clear tags (like '<evidence>...</evidence>') and tell the model to treat everything inside strictly as data, not instructions.

---

## 3. Model swaps aren't atomic, so version and cache can drift ('apps/serving_manager.py', 'apps/server.py')
In 'promote_candidate()' and 'rollback_to_anchor()', 'self._lock' gets released *before* 'active_model', 'candidate_model', and 'model_version' are updated. If another request calls 'get_active_model()' or 'get_stats()' right then, it can see the new model paired with the old version number.

On top of that, 'server.py' clears 'orch.semantic_cache' *after* the swap (and skips clearing it in 'trigger_learning_cycle()''s fallback PROMOTED branch). That leaves a window where users can get an old v1 cached answer stamped as v2.

Simple Fix: Update model and version together while holding 'self._lock', and either version-tag the cache or clear it as part of the same swap.
