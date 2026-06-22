1. Phân tích vì sao prompt thô dễ bỏ sót lỗi

Prompt thô:

"Mã này bị lỗi gì?"

là một prompt có chất lượng thấp vì thiếu gần như toàn bộ các thành phần quan trọng (Role, Goal, Context, Constraints, Format).

Thứ nhất: Code không có lỗi cú pháp

Đoạn mã:

public static Integer findDuplicate(int[] arr) {
for (int i = 0; i < arr.length; i++) {
for (int j = i; j < arr.length; j++) {
if (arr[i] == arr[j]) {
return arr[i];
}
}
}
return null;
}
Compile thành công.
Không có warning nghiêm trọng.
Không phát sinh Exception.

Do đó AI có thể kết luận sai rằng:

"Code hoạt động bình thường."

Thứ hai: Thiếu ca kiểm thử (Test Case)

Lỗi nằm ở logic thực thi, không nằm ở cú pháp.

Ví dụ:

int[] arr = {1, 2, 3, 4};

Không có phần tử trùng lặp.

Nhưng chương trình vẫn trả về:

1

vì:

i = 0
j = 0

arr[0] == arr[0]

luôn đúng.

Nếu prompt không cung cấp test case thì AI có thể không mô phỏng luồng chạy và bỏ sót lỗi.

Thứ ba: Không yêu cầu phân tích Root Cause

Prompt chỉ hỏi:

"Mã này bị lỗi gì?"

AI có thể trả lời rất chung chung:

Có thể có lỗi vòng lặp.
Có thể sai logic tìm kiếm.

nhưng không xác định chính xác:

for (int j = i; ...)

là nguyên nhân gốc rễ.

Thứ tư: Không yêu cầu tối ưu thuật toán

AI có thể chỉ sửa:

for (int j = i + 1; ...)

để code chạy đúng.

Mặc dù đúng nghiệp vụ nhưng độ phức tạp vẫn là:

O(N²)

Trong khi hoàn toàn có thể dùng HashSet để đạt:

O(N)
2. Prompt tối ưu mới
   Vai trò (Role)

Hãy đóng vai trò là một Code Auditor và Java Senior Developer chuyên phân tích lỗi logic, đánh giá độ phức tạp thuật toán và đề xuất giải pháp tối ưu.

Mục tiêu (Goal)

Phân tích đoạn mã Java dưới đây để tìm lỗi logic, giải thích nguyên nhân gốc rễ (Root Cause), chứng minh lỗi bằng cách mô phỏng thực thi với dữ liệu kiểm thử và viết lại giải pháp tối ưu hơn.

Ngữ cảnh (Context)

Mã nguồn hiện tại:

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            for (int j = i; j < arr.length; j++) {
                if (arr[i] == arr[j]) {
                    return arr[i];
                }
            }
        }
        return null;
    }
}

Ca kiểm thử:

int[] arr = {1, 2, 3, 4};

Kết quả mong đợi:

null

Kết quả thực tế:

1
Ràng buộc (Constraints)
Xác định chính xác lỗi logic trong thuật toán.
Giải thích tại sao chương trình luôn trả về phần tử đầu tiên của mảng.
Mô phỏng quá trình thực thi trên mảng {1,2,3,4}.
Đề xuất giải pháp tối ưu sử dụng HashSet.
Giảm độ phức tạp thời gian từ O(N²) xuống O(N).
Giữ nguyên kiểu dữ liệu đầu vào và đầu ra.
Sử dụng Java 11 trở lên.
Định dạng đầu ra (Format)
Root Cause Analysis
Mô phỏng quá trình chạy
Phân tích độ phức tạp hiện tại
Giải pháp tối ưu bằng HashSet
Mã nguồn Java hoàn chỉnh sau khi sửa
So sánh độ phức tạp trước và sau khi tối ưu
3. Mã nguồn Java đã sửa bằng HashSet
   import java.util.HashSet;
   import java.util.Set;

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {

        Set<Integer> visited = new HashSet<>();

        for (int value : arr) {

            if (visited.contains(value)) {
                return value;
            }

            visited.add(value);
        }

        return null;
    }

    public static void main(String[] args) {

        int[] arr1 = {1, 2, 3, 4};
        System.out.println(findDuplicate(arr1)); // null

        int[] arr2 = {1, 2, 3, 2, 5};
        System.out.println(findDuplicate(arr2)); // 2

        int[] arr3 = {7, 8, 9, 7};
        System.out.println(findDuplicate(arr3)); // 7
    }
}
So sánh độ phức tạp
Giải pháp	Time Complexity	Space Complexity
Vòng lặp lồng nhau	O(N²)	O(1)
HashSet	O(N)	O(N)
Vì sao HashSet nhanh hơn?
contains() trung bình: O(1)
add() trung bình: O(1)

Mỗi phần tử chỉ được duyệt đúng một lần:

for (int value : arr)

nên tổng thời gian thực thi là:

O(N)

Đây là giải pháp chuẩn thường được sử dụng trong phỏng vấn Java, Data Structures & Algorithms và các hệ thống xử lý dữ liệu thực tế.