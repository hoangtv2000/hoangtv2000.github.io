---
# Mẫu bài "Technical notes". Copy file này vào _posts/ với tên dạng YYYY-MM-DD-ten-bai.md rồi viết.
title: "Lowering a quantized Conv2D to a systolic array"
description: "Một câu tóm tắt, hiện ở danh sách bài và khi chia sẻ link."
section: notes
topics: [compiler, chip-architecture]   # chọn trong: compiler, ai-algorithms, chip-architecture
lang: en            # vi hoặc en
math: true          # bật nếu bài có công thức; bỏ dòng này nếu không
---

Đoạn mở: vấn đề là gì, người đọc sẽ hiểu được gì sau bài này.

## Code

```mlir
%0 = linalg.matmul ins(%A, %B : tensor<64x64xi8>, tensor<64x64xi8>)
                   outs(%C : tensor<64x64xi32>) -> tensor<64x64xi32>
```

## Công thức

Công thức nằm giữa dòng: $$y = \text{clamp}(\lfloor x / s \rceil + z)$$.

Công thức riêng một dòng (để trống một dòng trước và sau):

$$
C_{ij} = \sum_{k} A_{ik} \, B_{kj}
$$

## Hình

![Mô tả hình cho người không xem được ảnh](/assets/blog/ten-anh.png)
*Chú thích hình nằm ngay dưới ảnh.*

## Bảng

| Tiling | Cycles | SRAM (KB) |
|--------|-------:|----------:|
| 16x16  | 1 024  | 32        |
| 32x32  | 640    | 96        |
