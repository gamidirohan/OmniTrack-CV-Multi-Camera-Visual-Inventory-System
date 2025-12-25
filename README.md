# OmniTrack-CV: Multi-Camera Visual Inventory System
*Markerless real-time tracking for industrial inventory using YOLOv11 and Spatio-Temporal Fusion.*

## Project Overview
OmniTrack-CV is a decentralized microservices-based system designed for a godown-to-shop environment. It tracks glass bottle cases and tetrapacks across a 5-camera network (3 inside, 2 outside) using **Global ID synchronization**. 

By combining object detection with visual Re-ID, the system maintains "Perfect IDs" even as items move between non-overlapping camera views, eliminating the need for QR codes or physical markers.

---

## System Architecture

```mermaid
graph TD
    subgraph L1 ["Layer 1: Edge Ingestion"]
        direction TB
        CAM["5x IP Cameras<br/>Input: Physical World"]
        FRIGATE["Frigate NVR<br/>Input: RTSP Stream"]
        
        CAM -->|RTSP H.264/265| FRIGATE
    end

    subgraph L2 ["Layer 2: Perception Cluster"]
        direction TB
        YOLO["YOLOv11 + ByteTrack<br/>Input: Raw Pixels"]
        REID["torchreid OSNet<br/>Input: BBox Crops"]
        
        FRIGATE -->|Shared Memory<br/>Decoded Frames| YOLO
        YOLO -->|Image Crops<br/>JPG/PNG Tensors| REID
    end

    subgraph L3 ["Layer 3: Identity & Fusion"]
        direction TB
        VDB[("ChromaDB<br/>Vector Storage")]
        FUSION["Custom Python Logic<br/>Global ID & Hand-off<br/>MQTT Bus"]
        
        REID -->|512-d Vectors| VDB
        VDB -->|Similarity Scores| FUSION
        YOLO -->|Local IDs| FUSION
        FRIGATE -.->|Zone Events<br/>MQTT| FUSION
    end

    subgraph L4 ["Layer 4: Business & Inventory"]
        direction TB
        INV["InvenTree<br/>Stock Control Service<br/>Django REST API"]
        RDB[("PostgreSQL<br/>Audit Database")]
        
        FUSION -->|Transition Event| INV
        INV -->|Read/Write| RDB
    end

    %% Style Adjustments
    style FRIGATE fill:#f9f,stroke:#333,stroke-width:2px
    style YOLO fill:#bbf,stroke:#333,stroke-width:2px
    style FUSION fill:#dfd,stroke:#333,stroke-width:4px
    style INV fill:#ffd,stroke:#333,stroke-width:2px
