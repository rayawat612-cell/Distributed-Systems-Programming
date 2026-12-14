# Distributed Systems Programming

Collaborative academic projects by **Raya Wattad and Ameen Amer**, exploring distributed computing, cloud infrastructure and large-scale data processing in Java.

## Projects

| Project | Description | Technologies |
| --- | --- | --- |
| [Cloud PDF Processing](Cloud-PDF-Processing/) | Distributed manager–worker architecture for processing PDF tasks, queue-based communication, worker health monitoring and HTML summaries. | Java, AWS EC2, S3, SQS, Maven |
| [Hebrew Word Prediction](Hebrew-Word-Prediction/) | Multi-stage MapReduce pipeline for estimating trigram probabilities and sorting predictions using Hebrew language corpus statistics. | Java, Hadoop, MapReduce, AWS S3 |
| [MapReduce Semantic Similarity](MapReduce-Semantic-Similarity/) | Constructs lexical association vectors and computes 24-dimensional similarity features using four association measures and six similarity metrics. | Java, Hadoop, MapReduce, NLP, AWS S3 |

## Engineering concepts

- Distributed manager–worker coordination and asynchronous message queues
- Concurrent task processing, worker recovery and resource cleanup
- Cloud storage and compute provisioning
- MapReduce aggregation, joins and sorting
- Statistical language modeling and semantic similarity

## Building and running

Each subproject has its own Maven configuration and coursework documentation. Review the respective README.txt before building. Cloud execution requires an authorized AWS account and properly configured local credentials; resources may incur charges. Do not commit credentials, private inputs, or generated artifacts.

The original coursework reports describe the design and experiments. No fresh builds, cloud deployments, or performance benchmarks have been performed for this portfolio update.

## Credits

Joint academic work by Raya Wattad and Ameen Amer.
