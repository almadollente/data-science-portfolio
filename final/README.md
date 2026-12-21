# Bitcoin Limit Order Book Spread Change Estimator 

Moving a Jupyter notebook into a live cloud deployment is one of the best ways to upskill in ML engineering, especially if you can do it without paying for idle servers. This repo walks through a classic market microstructure task: predicting 5 second bid-ask spread changes `delta_spread_bps` on a Bitcoin limit order book. It trains a Huber-loss Gradient Boosted Regression model, `GBR_Huber`, on 12 order book features, compiles it into a 99.05 KB zero-pickle binary `gbr_arena.bin`, and deploys it to a live endpoint on AWS SageMaker Serverless Inference. Along the way, it verifies bit-for-bit numerical parity (`0.0` diff) across three environments, local scikit-learn, a 1.861µs p50 C++20 inference engine, and the live AWS endpoint.

* Custom binary serialization (gbr_arena.bin): proves that stripping out pickle and packing the scikit-learn trees into a flat binary didn't misalign a byte, drop a leaf, or corrupt a root index.  
* Floating-point & split precision: scikit-learn evaluates tree splits in float32 internally. If the C++20 engine or SageMaker NumPy code accidentally evaluated a boundary threshold in float64 (or used < instead of <=), a single row sitting on a split boundary would take the wrong branch and diverge.  
* Cloud plumbing: Proves that JSON encoding, the HTTP hop to SageMaker, input_fn feature key mapping, and output_fn formatting didn't scramble column order or silently cast types.

---

## Repository Structure:  
These notebooks live in the same `final/` folder and share the underlying Bitcoin LOB feature pipeline and model artifacts:

`final/lob_spread_estimator.ipynb` is the end-to-end notebook: trains `GBR_Huber`, compiles `gbr_arena.bin`, benchmarks `C++20` parity, deploys to AWS SageMaker Serverless, runs the live test suite, and tears down all AWS resources.  
  
`final/lob_microstructure_research.ipynb` is a research notebook covering exploratory order-book microstructure analysis and feature validation.

parent folder:
`final/` has shared LOB data inputs and generated deployment artifacts `gbr_arena.bin`, `schema.json`, `model.tar.gz`.

---

## Why This Matters  
The common walls when moving from research to production:
1. **Training-serving skew** The notebook says one thing, and the production engine outputs something slightly different. Here, all three runtimes—`scikit-learn`, local `C++20`, and AWS SageMaker—return the exact same prediction (`0.0` max absolute difference).
2. **Cloud cost vs. latency:** You wouldn't run a 5-second HFT strategy over a cloud HTTP hop (`155.5 ms` warm p50)—that's what the `C++20` binary is for. Instead, AWS SageMaker handles research APIs, risk monitoring, and auditing, scaling to zero when idle for roughly `$0.66/month` at 100k requests (that's 99.2% cheaper than an always-on `ml.m5.large` instance).

---

## How the AWS Stack Works:  
Everything is orchestrated directly from `final/lob_spread_estimator.ipynb` using `boto3`—no manual clicking in the AWS Console required:  
  
* **Amazon S3 (Private, AES-256):** Stores the `42.9 KB` `model.tar.gz` bundle with all public access blocked.
* **AWS IAM & STS:** Uses a least-privilege execution role (`lob-spread-est-v1-sm-role`) and hashes your AWS account ID at runtime via STS so no account numbers or credentials are ever hardcoded.
* **Amazon ECR:** Pulls AWS's managed `sagemaker-scikit-learn:1.4-2-cpu-py3` container image.
* **Amazon SageMaker Serverless:** Hosts `lob-spread-est-v1-ep` and runs custom fail-closed inference code.
* **Amazon CloudWatch Logs:** Captures container boot logs, SHA-256 artifact checks, HTTP `200` predictions, and rejected bad payloads.
  
---

## MLSecOps and Guardrails:  
  
> Standard `scikit-learn` deployments rely on `pickle`, which can execute arbitrary code on load (`CWE-502`). This project exports a data-only flat binary (`gbr_arena.bin`) and verifies its SHA-256 hash at container startup before parsing a single byte.
> Trained and evaluated on strict time-ordered splits with 5-second purge gaps (`3.499 bps` tail MAE across 152,699 unseen rows) to prevent lookahead leakage.
> Fail-closed API: Missing keys, `NaN`s, booleans, or out-of-bounds spreads trigger a `ModelError` instead of silent garbage predictions.

---

## Quickstart & Cleanup:  
  
1. Configure your local AWS CLI credentials (`aws configure`) for `us-east-1`.
2. Open and run `final/lob_spread_estimator.ipynb` top-to-bottom through Section 7a to train, benchmark `C++20` parity, deploy the live SageMaker endpoint, and run the automated test suite.
3. ALWAYS run Section 7b when finished becuase it deprovisions all 6 AWS resources (endpoint, endpoint config, model, S3 bucket, CloudWatch log group, and IAM role) and prints confirmation so your ongoing AWS bill stays `$0.00`.
