# How the three agents work

Start with the [browser examples](https://sushant-nemade.github.io/cloud-agent-patterns/). The cloud services use the same request shape and front-end flow, with three different ways of constructing the model input.

| Question | BriefBench | Lantern Desk | Learning Atlas |
|---|---|---|---|
| Where does context come from? | The current draft and a fixed rubric | One public text export loaded at startup | A BigQuery vector search for each question |
| What does the browser send? | `message` | `message` and `session_id` | `message` and `session_id` |
| What does the browser render? | Score, verdict, findings, and rewrite | A reply in the conversation | A reply and source links |
| What can prove it works? | A complete verdict with a score in range | A follow-up about a fact in the handbook | Relevant results with clickable catalog URLs |

## A request from browser to model

```mermaid
flowchart LR
    U[Browser] --> F[Flask on Cloud Run]
    F --> E[Draft and evaluation rubric]
    F --> N[Handbook and chat history]
    F --> R[BigQuery vector retrieval]
    E --> G[Gemini 3.5 Flash]
    N --> G
    R --> G
    G --> F
    F --> U
```

Each service serves its HTML on `GET /` and accepts JSON at `POST /chat`. The client renders returned text as text. Cloud Run runs as a Google service identity, which supplies Application Default Credentials to the Google SDKs.

### Evaluator

Open `evaluator/main.py` and read the instruction, the `VerdictResponse` schema, and then `answer()`. The instruction gives four rubric dimensions worth up to 25 points each. The model returns JSON conforming to the schema. Pydantic checks the fields before Flask returns them. The backend checks the score range, and the interface renders the improved release handoff as text.

Try a draft without an owner, deadline checks, or rollback plan. Then add specifics and compare the findings. The rubric provides structure. Scores can vary because the model assigns them.

### Navigator

Open `navigator/main.py`. At startup, the app requests the Google Doc text export and inserts it into its grounding instruction. A browser-generated session ID selects an in-memory chat. The second turn therefore has both the handbook and the preceding exchange. Updating the document takes effect when the service starts a fresh process.

Ask when the welcome desk volunteers should arrive. Then ask where they check in. The handbook says **8:30 a.m. at the east entrance**. Ask about parking to examine how the assistant handles missing information. Guidance to stay within the handbook is prompt-based. The deployment has no independent verifier for every generated claim.

### Researcher

Open `researcher/catalog.sql` and `researcher/main.py`. Setup saves the catalog entries, creates a remote model through a BigQuery connection, and writes the generated vectors into `badge_embeddings`. A request binds the question as a SQL parameter, embeds it with the same model, and runs `VECTOR_SEARCH` to retrieve up to four entries. Flask sends the retrieved text to Gemini and returns the original catalog URLs alongside the reply.

Ask about a failed Cloud Run deployment and check for links about deployment troubleshooting and build logs. Then ask about semantic search and compare the sources. The links show retrieved records. Relevance still needs review because nearest-neighbor search returns the closest available records even for weak matches.

## Operations and verification

- **Deployment.** Each service has a separate source directory, startup process and Cloud Run URL. Researcher has its own runtime account and access to BigQuery. BigQuery's connection service account calls the remote embedding model.
- **State.** Conversation history and request counts live in one worker process. Scaling to zero, restarts or redeployment can clear chat history. There is no durable conversation store.
- **Abuse and cost controls.** Requests have size limits, a per-client rate limit and an estimated Gemini usage threshold. Request rate, model token estimates and instance limits do not enforce a billing ceiling.
- **What was verified.** The event deployment passed unauthenticated homepage and input checks, structured responses, a grounded multi-turn Navigator request, and source-bearing Researcher responses. BigQuery returned 28 successful catalog embeddings. Browser checks rendered all three result types. This is functional verification of a demo deployment, with no production load or accuracy benchmark implied.
- **Public portfolio.** The interactive walkthrough uses fixed example responses served by GitHub Pages. It remains available when the event deployment expires. The public verification form for the original event closed before submission.

Useful reading on [Cloud Run deployment](https://docs.cloud.google.com/run/docs/deploying-source-code), [BigQuery vector search](https://docs.cloud.google.com/bigquery/docs/vector-search), and [Gemini's global endpoint](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-3-5-flash).
