# AI gateway blueprints for the London Lab

This repository packages a Torque blueprint and Helm chart for a single-replica LiteLLM proxy on London Lab OCPAI-02. The AI-Services launch form supports any combination of Mistral, OpenAI, Anthropic, and Local. Cisco AI Defense and Galileo observability are independent yes/no options.

It also provides a separate blueprint for a managed Cisco AI Defense MCP Gateway connection. That service sits between an MCP client such as OpenCode and MCP servers; it does not replace the LiteLLM model proxy.

## Files

- `blueprints/litellm.yaml`: Torque blueprint.
- `helm/litellm`: Helm chart referenced by the blueprint's `source.path`.
- `scripts/get-route-url.sh`: Reads the admitted OpenShift Route host for the Torque output.
- `blueprints/ai-defense-mcp-gateway.yaml`: Provisions an AI Defense MCPGateway connection protected by Duo.
- `scripts/manage-ai-defense-mcp-gateway.py`: Creates, queries, and deletes only the connection owned by that Torque environment.
- `blueprints/demo-*.yaml` and `graphics/demo-*.svg`: Solution Hub examples for Finance, Industry, Healthcare, Media, and Insurance (home & glass claims, claims triage, advisor post-call, health refunds, hail disaster playbook), plus a shared `demo-ai-platform`. Every grain is a shell step that only prints messages and returns illustrative values, so the orchestration graph, custom canvas, dashboard cards (AI security, business value, estimated cost, architecture) and deployment connection are populated without deploying infrastructure. Launch and publish **Demo AI Platform** first; the industry demos reference it through `env_references`.

## AI Defense MCP Gateway service

Launch the `ai-defense-mcp-gateway` blueprint in AI-Services after registering the intended upstream MCP servers in AI Defense and configuring a Duo MCP OAuth 2.1 application as an AI Defense IdP. Supply their server IDs, the Duo IdP configuration ID, and an AI Defense **tenant Management API key** as launch inputs. The LiteLLM Inspection API key cannot manage MCP connections. The optional connector ID is for servers reachable only through an AI Defense on-prem connector.

The blueprint creates an `MCPGateway` resource connection with inbound OAuth protection and reports its connection ID and HTTPS proxy URL. The resource uses a unique Torque environment name, and termination removes that connection only. It does not create the upstream MCP servers, Duo application, or runtime policy. **Attach and enable an MCP runtime policy and Duo group-to-tool rules before configuring OpenCode to use the URL.** Test both allowed and blocked tool calls. Cisco currently documents the MCP registry and resource-connection management APIs as beta; validate an actual launch against your tenant before using this service for production traffic.

Sources: [AI Defense resource connection API](https://developer.cisco.com/docs/ai-defense-management/create-resource-connection/), [Duo with AI Defense](https://duo.com/docs/aidefense), [Torque shell grain](https://docs.qtorque.io/blueprint-designer-guide/blueprints/shell-grain).

The blueprint uses `source.store: stack-litellm-blueprint` and `source.path: helm/litellm`. Connect this Git repository to Torque under that store name, or change `store` to its registered name. Select the Torque agent for **OCPAI-02** at launch. The proxy itself does not need a GPU; cluster choice matters for reaching a local model service and the external APIs.

The chart uses the pinned `ghcr.io/berriai/litellm-non_root:v1.108.0` image and a restricted container security context for OpenShift. The target namespace must contain the Secret below before launch. The Helm grain has `--create-namespace`, but create the namespace first if you need to create the Secret there.

## Credentials

Create a Kubernetes Secret in the target namespace before launching. Its default name is `litellm-credentials`; the `credentials_secret` input can select another existing name. Keep values out of Git. Provide these keys only as needed:

| Secret key | When needed |
| --- | --- |
| `LITELLM_MASTER_KEY` | Always; choose a strong `sk-` prefixed value. |
| `OPENAI_API_KEY` | OpenAI selected. |
| `MISTRAL_API_KEY` | Mistral selected. |
| `ANTHROPIC_API_KEY` | Anthropic selected. |
| `LOCAL_API_KEY` | OpenAI-compatible local server; use a non-secret placeholder value if the server does not require authentication. |
| `CISCO_AI_DEFENSE_API_KEY` | AI Defense enabled. |
| `GALILEO_API_KEY` | Observability enabled. |

Use your existing secret manager or OpenShift secret process. The London Lab note contains some credentials, but this repository contains none of their values. The `litellm` namespace on OCPAI-02 already has the required keys for the default Mistral, AI Defense, and Galileo choices. Create a Secret in any other namespace before launching there.

## Options

- **AI Defense:** Enabled by default. Cisco AI Defense inspects chat traffic before and after the model call. Cisco `block` verdicts and inspection errors block; Cisco `allow` verdicts let the request proceed, regardless of a later refusal generated by the model. The API key must belong to a connection with an enabled runtime policy; the proxy cannot supply that policy.
- **Observability:** Enabled by default. With AI Defense on, a custom Galileo callback sends one trace per successful request with the Cisco input span, the model span, and the Cisco output span in execution order. The root trace covers the full request; the model span covers the interval between guardrail checks. For inspected chat responses, LiteLLM releases the HTTP response after an allowed output check; delivery is not a separate Galileo span. With AI Defense off, LiteLLM's native Galileo callback logs LLM calls. Both use the existing **liteLLM gateway** project (`c31f19d9-d20d-44f8-bd8b-3c361f71db7b`) and **litellm-requests** stream (`ffc69b3a-b792-4907-b331-64ddf162af5d`). Override either ID in the launch form for another destination. Galileo LLM spans can include model input and output, so use an approved project.
- **AI Defense traces:** Pre-call blocks and inspection failures have no model call, so the custom Cisco guardrail sends a guardrail-only trace. Post-call failures use the custom callback to group the LLM and guardrail spans. Guardrail spans include the LiteLLM call ID, direction, verdict metadata, duration, and Cisco event ID; they omit prompt and response text. Delivery is best effort and never changes the Cisco enforcement decision. This adapter targets the pinned LiteLLM `v1.108.0` image; verify it before changing the image tag.
- **OpenCode sessions:** Install [the OpenCode plugin](examples/opencode/plugins/litellm-galileo-session.js) in `~/.config/opencode/plugins/` and restart OpenCode. It sends the current OpenCode session ID in a request header only for the `litellm` provider. The proxy uses that ID as Galileo's `session_external_id`, so separate allowed and blocked LiteLLM calls appear in the same Galileo session. Each API call remains its own trace with its own verdict and call ID. For OpenCode calls with system messages, Cisco AI Defense scans untrusted messages first and then the full conversation; either BLOCK stops the request before Mistral. An input BLOCK rejects other in-flight responses and later calls in that session for 24 hours while this proxy process remains running. If a parallel call already passed its input check, its prompt may have reached the model before the BLOCK arrives; the proxy still withholds its response. A new pod does not retain the block state.
- **Local:** Choose Ollama or an OpenAI-compatible server. Set a URL reachable from the LiteLLM pod. The chart deploys only the LiteLLM proxy; it does not deploy the local model server.

The chart creates an OpenShift Route for each release with edge TLS and HTTP-to-HTTPS redirect. The blueprint defaults `route_host` to `litellm-litellm.apps.ocpai-02.emea-geo-lab.com`, so replacement deployments can keep the same address. Change the launch input if you need another host. Only one active Route may claim a host; remove the old deployment before launching its replacement at the same address. The blueprint reports the admitted `route_url` as a clickable output. The in-cluster `service_url` remains available for workloads inside OCPAI-02. The Route is Helm-managed and is removed with its release.

This is a lean gateway deployment. It does not provision PostgreSQL or Redis, so it does not provide persistent virtual keys, spend tracking, or multi-replica operation. For those features, use LiteLLM's production chart with managed data stores.

## Validation and launch

Run `helm lint helm/litellm` and render the options you intend to use with `helm template`. Torque server validation and launch require a configured Torque API token, a space, and a connected repository. The selected Torque agent needs permission to create OpenShift Routes and run the post-install Route lookup in the chosen namespace.

Sources: [Torque Helm grain](https://docs.qtorque.io/blueprint-designer-guide/blueprints/helm-grain), [LiteLLM deployment](https://docs.litellm.ai/docs/proxy/deploy), [LiteLLM Galileo callback](https://docs.litellm.ai/docs/proxy/logging).
