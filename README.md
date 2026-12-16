# rtk pipeline · laya-delegate

Numbers on this card are self-reported by the author's own rtk. rtk verifies nothing.

## Install

```
rtk init -g --pipeline laya-delegate
```

Needs rtk 1.4.0 or newer. `rtk init` installs the pipeline, then offers to install Laya as a user service and turns its rules on; `rtk pipeline add github:aeppling/rtk-pipeline-laya-delegate` installs the pipeline only, and its Laya rules stay off until Laya runs.

Laya, the AI model this pipeline asks before routing a call, runs on your CPU: it needs about 2 GB of free RAM, and on a slow CPU each tool call waits longer.

rtk shows this pipeline's rules and asks before anything installs, and pins the install to a commit. A pipeline can rewrite the commands your agent runs, filter and replace what it reads, and send content to any upstream it declares — review the rules and install only what you trust. RTK does not review or endorse shared pipelines; the author is responsible for this repo, and you are responsible for what you install.

## What it does

- **before read** — delegate -> bulk-read when file_lines_gt=350, score.need_lte=0.65, whole_file=true
- **before read** — delegate -> bulk-read when class.kind_in=["write", "data"], recent_calls_matches='^(Bash|Read|Grep|Glob) [^|]*( \| (Bash|Read|Grep|Glob) [^|]*)?$'
- **before shell** — delegate -> investigate when class.kind_in=["write", "data"], command_matches='^(cd [^;&]+(;|&&) *)?(ls|cat|head|tail|grep|rg|find|tree|pwd|echo|which|wc|file|stat|du|for|while|awk|nl|xxd|git|sed -n)\b', recent_calls_matches='^(Bash|Read|Grep|Glob) [^|]*( \| (Bash|Read|Grep|Glob) [^|]*)?$'
- **before shell** — rewrite -> rtk
- **after read** — compress [lockfile] when basename_in=["package-lock.json", "Cargo.lock", "yarn.lock", "pnpm-lock.yaml"]
- **after shell** — compress [term] when is_rtk_command=false
- **after search** — compress [matches] when format="matches"
- **after web** — compress [web]
- **proxy tool result** — compress [ansi, progress, dedup]

_No recorded activity yet — run some sessions with this pipeline active, then re-run `rtk pipeline share`._

## user pipeline.toml

```toml
# laya-delegate — RTK output filtering + Laya-routed delegation to a Haiku sub-agent.
#
# Best gains (Claude Opus 5.5, SkillsBench, 48 trials per arm vs stock Claude
# Code): -30% cost on parallel-tfidf-search, -19.5% on the full suite in one
# day, -13.9% over both days, reward unchanged.
#
# NEEDS: Laya on this computer, declared below as [dependency.laya]. The
# routing decisions come from Laya (@receptron/laya, a small local classifier;
# Node 20+, ~1.7 GB model download on first start). rtk asks before installing
# it, checks the package's sha512, serves it on 127.0.0.1:41733 and starts it
# again when a tool call finds it stopped; no key is needed. Older rtk releases
# without pipeline dependencies refuse this file (E001 unknown section). Without
# Laya, every Laya-gated rule stays silent and only RTK's output filtering applies.
#
# What it does
# - Laya labels the task: bug / setup / write / data.
# - On write and data tasks, RTK refuses the agent's first looking command or
#   file read (call 2 or 3) and asks it to hand the investigation to the Explore
#   sub-agent on Haiku; the agent then works from the sub-agent's report.
# - Bug and setup tasks are left alone.
# - Whole-file reads over 350 lines that need little exact text are answered by
#   a Haiku summary (needs an Anthropic API key; skipped on subscription logins).
# - Everything else is standard RTK output filtering.
#
# Benchmark — SkillsBench, Claude Opus 5.5, 6 tasks, 4 trials per arm, run on
# two days (2026-10-18, 2026-10-19) with OFF (stock Claude Code) in the same
# batch: 48 trials per arm. Mean cost per trial, both days averaged:
#
#   task                       OFF      laya-delegate
#   parallel-tfidf-search      $1.345   $0.946   -30%
#   python-scala-translation   $1.002   $0.867   -13%
#   fix-visual-stability       $0.538   $0.448   -17%
#   fix-build-google-auto      $0.319   $0.303    -5%
#   fix-erlang-ssh-cve         $0.198   $0.191    -4%
#   debug-trl-grpo             $0.185   $0.333   +80%
#   total                      $3.587   $3.088   -13.9%   reward 0.81 -> 0.81
#
# Actions triggered over the 48 trials: 29 refusals, 28 Haiku sub-agent
# hand-offs (24 trials delegated), 77.5K tokens removed by RTK filtering
# (14% of filtered command output). Savings come from write/port tasks; on
# short bug tasks the agent's own path dominates (debug-trl-grpo: one or two long
# trials per day). Details: RESULTS.md, results.tsv.
schema_version = 1

[pipeline]
name    = "laya-delegate"
rtk_min = "1.4.0"
extends = ["rtk:posthook", "rtk:delegate-reads"]

[upstream.judge]
provider     = "laya"
model        = "laya"
base_url     = "http://127.0.0.1:41733/v1/systemone"
api_key_env  = "RTK_LAYA_TOKEN"
timeout_secs = 60

[upstream.haiku]
provider     = "anthropic"
model        = "claude-haiku-5-5"
timeout_secs = 90

[classifier.need]
upstream     = "judge"
question     = "score"
instructions = "How much of this file's exact text does the agent need for its next step?"
rubric       = ["none: a short summary is enough", "a few exact lines", "most of the file verbatim"]
input_chars  = 2000

[classifier.kind]
upstream     = "judge"
question     = "choice"
instructions = "What kind of work is this coding task?"
input_chars  = 2000
min_confidence = 0.0

[classifier.kind.labels]
bug   = "find and fix a bug by reading source code closely"
setup = "understand or repair a build, configuration, dependency or environment"
write = "write new code, a script or a port"
data  = "analyse data or files and report results"

[task.investigate]
kind         = "digest"
upstream     = "haiku"
temperature  = 0
context      = true

[task.bulk-read]
kind         = "summarize"
upstream     = "haiku"
temperature  = 0
context      = true
instructions = "You read a file for a coding agent that will NOT see it, only your reply. First answer what the agent needs for its current step, in a few terse lines, with exact identifiers. Then map the file: one line on what it is; every class, function and method with its exact signature, in file order. Then quote verbatim, grouped under the name of the function that contains them, the lines whose exact text the agent would most need for its step (non-obvious arithmetic, constants, conditions, error handling, config values). Never give line numbers. Never paraphrase code you quote. No advice, no headings. End with exactly: (Exact text: grep -n a quoted line, then Read that file with offset and limit, at most 350 lines.)"

[override.shunt-large-read]
enabled = false

[[hook.before_tool.read]]
name   = "answer-big-reads"
when   = { file_lines_gt = 350, whole_file = true, "score.need_lte" = 0.65 }
action = "route"
task   = "bulk-read"
mode   = "answer"

[[directive]]
name = "explore-in-subagent"
text = """
When RTK asks you to hand an investigation to the Explore sub-agent, call it on the haiku model (Agent tool: subagent_type "Explore", model "haiku") with one precise question built from the task, ask it for file paths, line numbers and the exact lines you will need, and work from its report instead of repeating its searches.
"""

[[hook.before_tool.shell]]
name    = "delegate-investigation"
when    = { command_matches = "^(cd [^;&]+(;|&&) *)?(ls|cat|head|tail|grep|rg|find|tree|pwd|echo|which|wc|file|stat|du|for|while|awk|nl|xxd|git|sed -n)\\b", recent_calls_matches = "^(Bash|Read|Grep|Glob) [^|]*( \\| (Bash|Read|Grep|Glob) [^|]*)?$", "class.kind_in" = ["write", "data"] }
action  = "route"
task    = "investigate"
mode    = "suggest"
message = "Do not run this search or open these files yourself: hand the investigation to the Explore sub-agent (Agent tool: subagent_type \"Explore\", model \"haiku\") with one precise question, and ask it for file paths, line numbers and the exact lines you will need. Then work from its report."

[[hook.before_tool.read]]
name    = "delegate-investigation-read"
when    = { recent_calls_matches = "^(Bash|Read|Grep|Glob) [^|]*( \\| (Bash|Read|Grep|Glob) [^|]*)?$", "class.kind_in" = ["write", "data"] }
action  = "route"
task    = "bulk-read"
mode    = "suggest"
message = "Do not run this search or open these files yourself: hand the investigation to the Explore sub-agent (Agent tool: subagent_type \"Explore\", model \"haiku\") with one precise question, and ask it for file paths, line numbers and the exact lines you will need. Then work from its report."

# Laya runs on this computer, installed only after you say yes. rtk checks
# the package's sha512 before anything runs, serves it on 127.0.0.1:41733
# with the server below, and it exits after 30 idle minutes.
[dependency.laya]
about     = "Laya, an open-source decision model the judge asks"
needs     = "fast CPU + 2 GB free RAM (runs locally); Laya runs an AI model on your CPU, so on a slow one each tool call waits longer; not on Intel Macs (onnxruntime ships no build for them); Node.js 20+; ~1.7 GB of model weights downloaded on first start (kept in ~/.cache/receptron-laya)"
npm       = "@receptron/laya@0.2.0"
integrity = "sha512-C7eBcUUj/S4Mn2ccQoqflZghEi9OPu6RBUbSjcbnuPbQQAWTVFGxDRoLyyP59hm2t4oF8JbE+dP0IaUE58XsJQ=="
npm_lock  = '''
{
  "name": "w",
  "lockfileVersion": 3,
  "requires": true,
  "packages": {
    "": {
      "dependencies": {
        "@receptron/laya": "0.2.0"
      }
    },
    "node_modules/@huggingface/tokenizers": {
      "version": "0.2.0",
      "resolved": "https://registry.npmjs.org/@huggingface/tokenizers/-/tokenizers-0.2.0.tgz",
      "integrity": "sha512-LidMHe1FpcSYH4vcSjXooda34pC0M8m1gmDOv7SQi6Iv+ib1zX7J3sHBCC9/3FPCkn2k1b55FneVqMRxrr99pg==",
      "license": "Apache-2.0"
    },
    "node_modules/@receptron/laya": {
      "version": "0.2.0",
      "resolved": "https://registry.npmjs.org/@receptron/laya/-/laya-0.2.0.tgz",
      "integrity": "sha512-C7eBcUUj/S4Mn2ccQoqflZghEi9OPu6RBUbSjcbnuPbQQAWTVFGxDRoLyyP59hm2t4oF8JbE+dP0IaUE58XsJQ==",
      "license": "MIT",
      "dependencies": {
        "@huggingface/tokenizers": "^0.2.0",
        "onnxruntime-node": "^1.22.0"
      },
      "engines": {
        "node": ">=20"
      }
    },
    "node_modules/adm-zip": {
      "version": "0.6.1",
      "resolved": "https://registry.npmjs.org/adm-zip/-/adm-zip-0.6.1.tgz",
      "integrity": "sha512-Xwrja8nx9e5o2N1my4DsKCeKpdrnACyr1wtbPxBDgGzKzKyE9kRtBFA8mWldI+RVlD7CBZNWY/wQ2+ydwOR6kQ==",
      "license": "MIT",
      "engines": {
        "node": ">=14.0"
      }
    },
    "node_modules/define-data-property": {
      "version": "1.1.4",
      "resolved": "https://registry.npmjs.org/define-data-property/-/define-data-property-1.1.4.tgz",
      "integrity": "sha512-rBMvIzlpA8v6E+SJZoo++HAYqsLrkg7MSfIinMPFhmkorw7X+dOXVJQs+QT69zGkzMyfDnIMN2Wid1+NbL3T+A==",
      "license": "MIT",
      "dependencies": {
        "es-define-property": "^1.0.0",
        "es-errors": "^1.3.0",
        "gopd": "^1.0.1"
      },
      "engines": {
        "node": ">= 0.4"
      },
      "funding": {
        "url": "https://github.com/sponsors/ljharb"
      }
    },
    "node_modules/define-properties": {
      "version": "1.2.1",
      "resolved": "https://registry.npmjs.org/define-properties/-/define-properties-1.2.1.tgz",
      "integrity": "sha512-8QmQKqEASLd5nx0U1B1okLElbUuuttJ/AnYmRXbbbGDWh6uS208EjD4Xqq/I9wK7u0v6O08XhTWnt5XtEbR6Dg==",
      "license": "MIT",
      "dependencies": {
        "define-data-property": "^1.0.1",
        "has-property-descriptors": "^1.0.0",
        "object-keys": "^1.1.1"
      },
      "engines": {
        "node": ">= 0.4"
      },
      "funding": {
        "url": "https://github.com/sponsors/ljharb"
      }
    },
    "node_modules/es-define-property": {
      "version": "1.0.1",
      "resolved": "https://registry.npmjs.org/es-define-property/-/es-define-property-1.0.1.tgz",
      "integrity": "sha512-e3nRfgfUZ4rNGL232gUgX06QNyyez04KdjFrF+LTRoOXmrOgFKDg4BCdsjW8EnT69eqdYGmRpJwiPVYNrCaW3g==",
      "license": "MIT",
      "engines": {
        "node": ">= 0.4"
      }
    },
    "node_modules/es-errors": {
      "version": "1.3.0",
      "resolved": "https://registry.npmjs.org/es-errors/-/es-errors-1.3.0.tgz",
      "integrity": "sha512-Zf5H2Kxt2xjTvbJvP2ZWLEICxA6j+hAmMzIlypy4xcBg1vKVnx89Wy0GbS+kf5cwCVFFzdCFh2XSCFNULS6csw==",
      "license": "MIT",
      "engines": {
        "node": ">= 0.4"
      }
    },
    "node_modules/escape-string-regexp": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/escape-string-regexp/-/escape-string-regexp-4.0.0.tgz",
      "integrity": "sha512-TtpcNJ3XAzx3Gq8sWRzJaVajRs0uVxA2YAkdb1jm2YkPz4G6egUFAyA3n5vtEIZefPk5Wa4UXbKuS5fKkJWdgA==",
      "license": "MIT",
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/global-agent": {
      "version": "4.1.10",
      "resolved": "https://registry.npmjs.org/global-agent/-/global-agent-4.1.10.tgz",
      "integrity": "sha512-6F/ezEc7abURVy4k1c2845oPZIanlDukw0sQFZZpqp7ep4zv+FnveY9Bl0G+n0qklm1sc8xgtgGVGFVSfFzjAw==",
      "license": "BSD-3-Clause",
      "dependencies": {
        "globalthis": "^1.0.2",
        "matcher": "^4.0.0",
        "semver": "^7.3.5",
        "serialize-error": "^8.1.0"
      },
      "engines": {
        "node": ">=10.0"
      }
    },
    "node_modules/globalthis": {
      "version": "1.0.4",
      "resolved": "https://registry.npmjs.org/globalthis/-/globalthis-1.0.4.tgz",
      "integrity": "sha512-DpLKbNU4WylpxJykQujfCcwYWiV/Jhm50Goo0wrVILAv5jOr9d+H+UR3PhSCD2rCCEIg0uc+G+muBTwD54JhDQ==",
      "license": "MIT",
      "dependencies": {
        "define-properties": "^1.2.1",
        "gopd": "^1.0.1"
      },
      "engines": {
        "node": ">= 0.4"
      },
      "funding": {
        "url": "https://github.com/sponsors/ljharb"
      }
    },
    "node_modules/gopd": {
      "version": "1.2.0",
      "resolved": "https://registry.npmjs.org/gopd/-/gopd-1.2.0.tgz",
      "integrity": "sha512-ZUKRh6/kUFoAiTAtTYPZJ3hw9wNxx+BIBOijnlG9PnrJsCcSjs1wyyD6vJpaYtgnzDrKYRSqf3OO6Rfa93xsRg==",
      "license": "MIT",
      "engines": {
        "node": ">= 0.4"
      },
      "funding": {
        "url": "https://github.com/sponsors/ljharb"
      }
    },
    "node_modules/has-property-descriptors": {
      "version": "1.0.2",
      "resolved": "https://registry.npmjs.org/has-property-descriptors/-/has-property-descriptors-1.0.2.tgz",
      "integrity": "sha512-55JNKuIW+vq4Ke1BjOTjM2YctQIvCT7GFzHwmfZPGo5wnrgkid0YQtnAleFSqumZm4az3n2BS+erby5ipJdgrg==",
      "license": "MIT",
      "dependencies": {
        "es-define-property": "^1.0.0"
      },
      "funding": {
        "url": "https://github.com/sponsors/ljharb"
      }
    },
    "node_modules/matcher": {
      "version": "4.0.0",
      "resolved": "https://registry.npmjs.org/matcher/-/matcher-4.0.0.tgz",
      "integrity": "sha512-S6x5wmcDmsDRRU/c2dkccDwQPXoFczc5+HpQ2lON8pnvHlnvHAHj5WlLVvw6n6vNyHuVugYrFohYxbS+pvFpKQ==",
      "license": "MIT",
      "dependencies": {
        "escape-string-regexp": "^4.0.0"
      },
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/object-keys": {
      "version": "1.1.1",
      "resolved": "https://registry.npmjs.org/object-keys/-/object-keys-1.1.1.tgz",
      "integrity": "sha512-NuAESUOUMrlIXOfHKzD6bpPu3tYt3xvjNdRIQ+FeT0lNb4K8WR70CaDxhuNguS2XG+GjkyMwOzsN5ZktImfhLA==",
      "license": "MIT",
      "engines": {
        "node": ">= 0.4"
      }
    },
    "node_modules/onnxruntime-common": {
      "version": "1.31.1",
      "resolved": "https://registry.npmjs.org/onnxruntime-common/-/onnxruntime-common-1.31.1.tgz",
      "integrity": "sha512-F+nnYNiQtmNJ95V6R/isBJqiVpdANCrsMEg1OaF+Bkbl3GAtzWLR7Ng17Ld0QtYtYJyotOHPJzOQn1Y6PLZjpg==",
      "license": "MIT"
    },
    "node_modules/onnxruntime-node": {
      "version": "1.31.1",
      "resolved": "https://registry.npmjs.org/onnxruntime-node/-/onnxruntime-node-1.31.1.tgz",
      "integrity": "sha512-ijnSghbDHVWaQ2nDPmVccPlCHI8kH1Mx1aJ4a/qzRP16bBcVs4E3EqZQKZCkhWnbqN1tuQWxagimFtDpbPYYQw==",
      "hasInstallScript": true,
      "license": "MIT",
      "os": [
        "win32",
        "darwin",
        "linux"
      ],
      "dependencies": {
        "adm-zip": "^0.6.0",
        "global-agent": "^4.1.3",
        "onnxruntime-common": "1.31.1"
      }
    },
    "node_modules/semver": {
      "version": "7.8.6",
      "resolved": "https://registry.npmjs.org/semver/-/semver-7.8.6.tgz",
      "integrity": "sha512-9lpSSU4Mly3mrtruwLs1eLK6+gzbzqeBFwRNjIjE+9LuDpWdYctrQlQ3ej1Ilgi7gknpsTRnPoLP8DpCHqHIJw==",
      "license": "ISC",
      "bin": {
        "semver": "bin/semver.js"
      },
      "engines": {
        "node": ">=10"
      }
    },
    "node_modules/serialize-error": {
      "version": "8.1.0",
      "resolved": "https://registry.npmjs.org/serialize-error/-/serialize-error-8.1.0.tgz",
      "integrity": "sha512-3NnuWfM6vBYoy5gZFvHiYsVbafvI9vZv/+jlIigFn4oP4zjNPK3LhcY0xSCgeb1a5L8jO71Mit9LlNoi2UfDDQ==",
      "license": "MIT",
      "dependencies": {
        "type-fest": "^0.20.2"
      },
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    },
    "node_modules/type-fest": {
      "version": "0.20.2",
      "resolved": "https://registry.npmjs.org/type-fest/-/type-fest-0.20.2.tgz",
      "integrity": "sha512-Ne+eE4r0/iWnpAxD852z3A+N0Bt5RN//NjJwRd2VFHEmrywxf5vsZlh4R6lixl6B+wz/8d+maTSAkN1FIkI3LQ==",
      "license": "(MIT OR CC0-1.0)",
      "engines": {
        "node": ">=10"
      },
      "funding": {
        "url": "https://github.com/sponsors/sindresorhus"
      }
    }
  }
}
'''
node      = 20
run       = ["node", "server.mjs"]
listen    = "127.0.0.1:41733"
env       = { LAYA_PORT = "41733", LAYA_IDLE_SECS = "1800", ONNXRUNTIME_NODE_INSTALL = "skip" }

[dependency.laya.files]
"server.mjs" = '''
import { createServer } from "node:http";
import { Laya } from "@receptron/laya";

const PORT = Number(process.env.LAYA_PORT ?? 41733);
const HOST = process.env.LAYA_HOST ?? "127.0.0.1";
const IDLE_SECS = Number(process.env.LAYA_IDLE_SECS ?? 1800);
const state = { phase: "loading", file: "", received: 0, total: 0 };
let laya = null;
let lastUse = Date.now();
let logged = { file: "", pct: -10 };

const server = createServer((req, res) => {
  if (req.method === "GET" && req.url === "/health") {
    if (laya) return res.end("ok");
    const pct = state.total ? Math.floor((state.received / state.total) * 100) : 0;
    res.statusCode = 503;
    return res.end(state.phase === "downloading" ? `downloading ${state.file} ${pct}%` : "loading the model");
  }
  if (req.method !== "POST" || !req.url.startsWith("/v1/systemone")) {
    res.statusCode = 404;
    return res.end();
  }
  if (!laya) {
    res.statusCode = 503;
    return res.end(JSON.stringify({ error: "loading" }));
  }
  lastUse = Date.now();
  let body = "";
  req.setEncoding("utf8");
  req.on("data", (c) => { body += c; if (body.length > 1_000_000) req.destroy(); });
  req.on("end", async () => {
    try {
      const { state: input, questions } = JSON.parse(body);
      const t0 = Date.now();
      const result = await laya.systemOne(input ?? "", questions ?? {});
      const answers = {};
      for (const [name, a] of Object.entries(result.answers)) {
        if (a.type === "score") {
          const levels = Object.keys(a.probabilities ?? {}).length;
          answers[name] = { ...a, score: levels > 1 ? a.score / (levels - 1) : a.score };
        } else answers[name] = a;
      }
      console.log(`laya: verdict ${Date.now() - t0}ms chars=${(input ?? "").length}`);
      res.setHeader("content-type", "application/json");
      res.end(JSON.stringify({ model: result.model, answers, usage: result.usage }));
    } catch (e) {
      console.error("laya: request failed", e);
      res.statusCode = 400;
      res.end(JSON.stringify({ error: "Bad request" }));
    }
  });
});
server.on("error", (e) => {
  console.error(`laya: cannot listen on ${HOST}:${PORT}: ${e.message}`);
  process.exit(1);
});
server.listen(PORT, HOST, () => console.log(`laya: listening on ${HOST}:${PORT}/v1/systemone`));

try {
  laya = await Laya.load({
    onProgress: ({ file, received, total }) => {
      state.phase = "downloading";
      state.file = file;
      state.received = received;
      state.total = total;
      const pct = total ? Math.floor((received / total) * 100) : 0;
      if (file !== logged.file || pct >= logged.pct + 10) {
        logged = { file, pct };
        console.log(`laya: downloading ${file} ${pct}%`);
      }
    },
  });
} catch (e) {
  console.error("laya: model failed to load", e);
  process.exit(1);
}
state.phase = "ready";
lastUse = Date.now();
console.log("laya: model warm");

if (IDLE_SECS > 0) {
  setInterval(() => {
    if (Date.now() - lastUse > IDLE_SECS * 1000) {
      console.log(`laya: idle ${IDLE_SECS}s, exiting`);
      process.exit(0);
    }
  }, 60000).unref();
}
'''
```

Measured by [rtk](https://github.com/rtk-ai/rtk) v1.0.1 on 2026-10-19.

Install this pipeline: `rtk pipeline add <url-of-this-card>`
