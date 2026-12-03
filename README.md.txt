chu-de-09-cay-gia-pha
├── .github
│   └── workflows
│       └── test-and-benchmark.yml
├── docs
│   └── BAO_CAO_CHU_DE_09.md
├── outputs
│   └── .gitkeep
├── src
│   ├── __init__.py
│   ├── family_tree_core.py      # Thành viên 1 & 2 Person, Cây, BST, Queue, Đệ quy, Sort, Binary Search, Chu trình, Sinh dữ liệu
│   ├── ui_tkinter.py            # Thành viên 3 Giao diện Tkinter (8 chức năng + sinh dữ liệu)
│   ├── ui_cli.py                # Thành viên 3 Giao diện CLI song song
│   ├── benchmark.py             # Thành viên 3 Đo hiệu năng (seed cố định, 10^3..10^5, =5 lần lấy min)
│   └── plots.py                 # Thành viên 3 Sinh 3 biểu đồ chuẩn tên trụcđơn vịchú giải
├── tests
│   └── test_family_tree.py      # Thành viên 2 Kiểm thử tự động + đối chứng với sorted, bisect, dict
├── .gitignore
└── README.md