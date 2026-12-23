# Ali (Farzad) Jamali

**AI & Computer Vision Engineer | Mechanical Engineer | MPhil researcher, University of Salford**

I build AI systems that work on real industrial and commercial data: computer vision for inspection and documents, retrieval and agents over LLMs, and recommenders. My MPhil research at the University of Salford (thesis submitted, degree pending) is on evidence-grounded multimodal recommendation, and I teach Deep Learning there. Before that I trained as a mechanical engineer and worked on a dual-axis solar tracker, so I still like projects where software meets physical systems.

## Delivered and research

- [evidence-based-fashion-recommender](https://github.com/alifarzadjamali/evidence-based-fashion-recommender): MPhil research. CLIP retrieval, reranking with a source-grounded fashion rule base, and LLM explanations whose claims are checked against the rule trace.
- [fashion-compatibility-benchmark](https://github.com/alifarzadjamali/fashion-compatibility-benchmark): controlled benchmark of frozen visual representations (ResNet50, DINOv3, CLIP, SigLIP2 and others) for outfit compatibility on Polyvore, IQON3000 and a human-rated set. Paper under peer review.
- [wpp-recommender-lab](https://github.com/alifarzadjamali/wpp-recommender-lab): public version of the recommender and analytics platform delivered for World Privilege Plus, rebuilt on public event data. Three recommenders compared offline, and a FastAPI service with Docker and Prometheus metrics.
- [LLM-output-homogenization](https://github.com/alifarzadjamali/LLM-output-homogenization): do LLM answers vary less than human answers? Vendi score, Distinct-2 and MMD with permutation tests across five models and four datasets. Manuscript in preparation.

## Computer vision and robotics

- [vision-guided-robotic-sorting](https://github.com/alifarzadjamali/vision-guided-robotic-sorting): vision-guided pick-and-sort cell. Card detection with YOLO, DINOv3 and ORB matching, condition flags, and a simulated KUKA arm that sorts each card into accept, review or reject bins.
- [industrial-fabric-defect-inspection](https://github.com/alifarzadjamali/industrial-fabric-defect-inspection): U-Net defect segmentation on AITEX with leakage-safe splits and a locked holdout, connected to a simulated conveyor reject station.
- [floor-plan-document-intelligence](https://github.com/alifarzadjamali/floor-plan-document-intelligence): SegFormer segmentation and Tesseract OCR that turn floor plans into structured building data.
- [dual-axis-solar-tracker](https://github.com/alifarzadjamali/dual-axis-solar-tracker): Python reconstruction of a published dual-axis polar tracker: solar geometry, axis kinematics, drive sizing, PI position control, an Arduino sketch and a clear-sky energy comparison with a fixed panel.

## LLM, RAG and agents

- [agentic-document-rag](https://github.com/alifarzadjamali/agentic-document-rag): agentic RAG in LangGraph with routing and retry decisions in the agent state, conversation memory, an MCP server, FAISS and Chroma backends, and an evaluation harness with a regression gate.
- [fashion-graphrag-agents](https://github.com/alifarzadjamali/fashion-graphrag-agents): multi-agent assistant over a fashion knowledge graph, with a LangGraph supervisor, long-term memory and MCP tools. Graph, vector and hybrid retrieval are compared on labelled cases.
- [supplier-catalog-intelligence](https://github.com/alifarzadjamali/supplier-catalog-intelligence): pulls products, prices and delivery terms out of supplier spreadsheets, PDFs and scans into a comparison where every value links back to its source.
- [practical-vlm-finetuning](https://github.com/alifarzadjamali/practical-vlm-finetuning): step-by-step QLoRA fine-tuning of Qwen2-VL on a custom image domain.

## Skills

- **Computer vision:** OpenCV, segmentation (U-Net, SegFormer), object detection (YOLO), OCR (Tesseract), feature matching (ORB), pose estimation, image embeddings (CLIP, DINOv3, SigLIP)
- **LLMs, RAG and agents:** LangChain, LangGraph, MCP, vector databases (Chroma, FAISS, Qdrant), knowledge graphs, Ollama, Hugging Face, QLoRA fine-tuning
- **Evaluation and research:** benchmark design, leakage-safe splits, bootstrap intervals and permutation tests, LLM output evaluation
- **ML and engineering:** Python, PyTorch, TensorFlow, scikit-learn, recommender systems, FastAPI, SQL, Docker, Linux, Git
- **Mechanical and control:** SolidWorks and FEA, MATLAB and Simulink, Arduino, motor position control, PyBullet simulation

## Publication

Gitifar S., Mirjalili A. S., Jamali A., Pirvalizadeh S., Fakhari V. [Experimental evaluation of the open-loop control method for a dual-axis solar tracker](https://doi.org/10.52547/mme.23.2.127). *Modares Mechanical Engineering*, 23(02), 127–138, 2023.

## Connect

[Website](https://alifarzadjamali.github.io/) · [LinkedIn](https://www.linkedin.com/in/alifarzadjamali/) · [Google Scholar](https://scholar.google.com/citations?hl=en&user=xd6LP18AAAAJ) · [ORCID](https://orcid.org/0009-0001-0678-4155) · [Email](mailto:ali292jamali@gmail.com)

### Fun fact

Started in Mechanical Engineering, somehow ended up training neural networks.
