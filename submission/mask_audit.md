# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Ở row này chỉ 37/1194 token (3.1%) mang loss: đúng khối `<tool_call>` gọi `assign_vehicle` cộng `<|im_end|>`, tức quyết định model phải tự đưa ra ở bước 3. Mọi thứ phía trước bị loại: system prompt (luật + schema tool), câu của người dùng, hai lượt gọi tool trước đó (`get_shipment`, `find_vehicles`) và hai `tool_response`. Tool result không được tính loss vì đó là dữ liệu do database trả về, không phải thứ model được phép viết; nếu train lên nó, model sẽ học cách tự bịa ra kết quả tra cứu (ví dụ tự viết danh sách xe rảnh) thay vì gọi tool và chờ. Mode `everything` đẩy số token có loss lên 1194/1194: phần lớn gradient lúc đó dồn vào việc chép lại system prompt và observation, còn quyết định thật chỉ chiếm ~3% tín hiệu. Kiểm tra cuối cho thấy vì sao phải tách mỗi quyết định thành một row: render cả trajectory một lần thì chỉ 1/4 lượt assistant có prompt inference là prefix của text train (các lượt giữa thiếu khối `<think></think>` rỗng mà lúc inference luôn có), còn với row "decision" thì prefix khớp (True).
