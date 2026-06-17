1. Prompt mới thiết kế
   "Hàm Java dưới đây đang tính thuế VAT (10%) nhưng chưa kiểm tra tính hợp lệ của dữ liệu đầu vào. Hãy rà soát và sửa lại code để chặn trường hợp số tiền hóa đơn (amount) truyền vào là số âm hoặc bằng 0. Nếu dữ liệu không hợp lệ, hãy ném ra một ngoại lệ (IllegalArgumentException) kèm thông báo lỗi rõ ràng."

2. Đoạn code Java đã được AI sửa đổi
   Java
   public class TaxCalculator {
   public static double calculateVAT(double amount) {
   // Kiểm tra điều kiện biên: chặn trường hợp giá trị hóa đơn <= 0
   if (amount <= 0) {
   throw new IllegalArgumentException("Giá trị hóa đơn phải lớn hơn 0.");
   }

        // Tính thuế VAT 10% khi dữ liệu đã hợp lệ
        return amount * 0.1;
   }
   }