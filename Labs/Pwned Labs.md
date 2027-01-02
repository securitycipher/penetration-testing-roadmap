# Pwned Labs

Pwned Labs is a hosted lab platform for attacking and defending **AWS, Azure, Google Cloud, Kubernetes, Entra ID and AI systems**. Labs run in live environments, so there is nothing to deploy in your own cloud account.

Pwned Labs: https://pwnedlabs.io/explore

## Cost

A few labs are free with an account. Most need a paid subscription. Each lab page says which it is.

## Free labs to start with

| Lab | Platform | What you practice |
|-----|----------|-------------------|
| [Intro to AWS IAM Enumeration](https://pwnedlabs.io/explore/intro-to-aws-iam-enumeration) | AWS | Working out what a set of AWS keys can do |
| [Azure Blob Container to Initial Access](https://pwnedlabs.io/explore/azure-blob-container-to-initial-access) | Azure | Finding and enumerating a public Blob container |
| [Reveal Hidden Files in Google Storage](https://pwnedlabs.io/explore/reveal-hidden-files-in-google-storage) | Google Cloud | Finding files in a bucket that will not list its contents |
| [Intro to Prompt Injection](https://pwnedlabs.io/explore/intro-to-prompt-injection) | AI | Pulling secrets out of an AI assistant |

The Kubernetes labs are paid. The [Kubernetes attack cheat sheet](https://pwnedlabs.io/resources/kubernetes-attack-cheat-sheet) is free.

## How it fits

1. Read the [AWS](../Cloud/AWS.md), [Azure](../Cloud/Azure.md) or [GCP](../Cloud/GCP.md) guide.
2. Do the matching free lab.
3. Deploy [CloudGoat](CloudGoat.md) or [Kubernetes Goat](Kubernetes%20Goat.md) to see the configuration behind the attack.
