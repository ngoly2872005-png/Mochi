# Mochi Study 🌸

Web app học tập & luyện IELTS chạy hoàn toàn trên trình duyệt, dùng AI miễn phí (Gemini / Groq / OpenRouter).

- **Hôm nay**: đếm ngược ngày thi, việc trong ngày theo lộ trình IELTS, mỗi ngày một cụm mới dùng được cho Writing hoặc Speaking
- **IELTS**: lộ trình đến ngày thi; học từ trong bài đọc hoặc script tự dán vào, tô highlight nhiều màu; làm đề Listening, Reading có chấm điểm; thi thử Speaking, nói với AI, forecast, có ghi âm để nghe lại và nhờ AI chấm phát âm; chấm Writing; luyện dịch hai chiều Anh Việt từ chính bài Writing của mình, theo câu, ý chính hoặc đoạn; biểu đồ band
- **Từ vựng**: ôn từ kiểu trắc nghiệm xen kẽ tự gõ, xoay quanh nghĩa tiếng Việt, từ đồng nghĩa và định nghĩa ngắn; Sổ từ có phiên âm IPA, tìm và lọc theo bộ; thêm từ bằng AI
- **Tiếng Trung**: thẻ từ HSK 1 đến 4 và từ đi làm, tập viết theo thứ tự nét, nghe, phát âm, trắc nghiệm, thi thử
- **Sổ câu sai**: ôn lại theo khoảng cách 1, 3, 7, 14, 30 ngày
- **Ôn thi đại học** (bật trong Cài đặt): lịch thi, lý thuyết và đề, luyện dịch Việt → Anh

Dữ liệu, đoạn ghi âm và API key chỉ lưu trong trình duyệt của người dùng (localStorage, IndexedDB). Bấm AI nghe thì đoạn ghi đó được gửi cho Google Gemini để chấm. Mỗi 7 ngày Mochi nhắc xuất file sao lưu một lần. Nhận giọng nói cần Chrome hoặc Edge.

Chữ Hán trong tab Tiếng Trung dùng phông [LXGW WenKai GB](https://github.com/lxgw/LxgwWenkaiGB) đã rút gọn, giấy phép SIL OFL 1.1 (xem `kai-OFL.txt`).

Phần Tập viết dùng [Hanzi Writer](https://github.com/chanind/hanzi-writer) (giấy phép MIT) và dữ liệu nét từ [Make Me a Hanzi](https://github.com/skishore/makemeahanzi) (Arphic Public License, xem `net/README.txt`).

Phiên âm IPA giọng Anh lấy từ [Britfone](https://github.com/JoseLlarena/Britfone) và [ipa-dict](https://github.com/open-dict-data/ipa-dict) (giấy phép MIT), đối chiếu trọng âm với CMU Pronouncing Dictionary (xem `ipa/README.txt`).
