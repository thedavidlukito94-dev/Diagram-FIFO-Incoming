```mermaid
flowchart TD
    A([Supplier Datang Membawa Barang]) --> B[Warehouse menerima barang di titik Incoming Material]

    B --> C[Warehouse Inspection]

    C --> D["Pemeriksaan dokumen penerimaan barang<br/>Kesesuaian kuantitas<br/>Pemeriksaan label barang"]

    D --> E{Warehouse OK?}

    E -- Tidak --> F[Hold / Klarifikasi kepada Supplier]
   

    E -- Ya --> G[Incoming QC Inspection]

    G --> H["Pemeriksaan kondisi packaging<br/>Physical Appearance<br/>Parameter lainnya sesuai Prosedur Incoming QC"]

    H --> I{Incoming QC OK?}

    I -- Tidak --> F[Hold / Klarifikasi kepada Supplier]
    
    I -- Ya --> K[Warehouse & Incoming QC memberikan tanda OK]

    K --> L[Barang Diizinkan untuk Unloading]

    L --> M[Incoming QC memasang Label Kedatangan]

    M --> N([Proses Penerimaan Barang Selesai])
