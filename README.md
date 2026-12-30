# Khung làm phim hoạt hình 2.5D bằng Blender và Python

Nhân vật là ảnh phẳng, đứng trong căn phòng 3D có đèn, có bóng, có máy quay chạy thật. Tất cả dựng bằng code, không cần vẽ tay, không cần biết dùng Blender.

![20 cú máy dựng từ bộ script này](xem-truoc.jpg)

Ảnh trên dựng thẳng từ code trong thư mục `2.5D_scripts`, chưa chỉnh gì.

**Tác giả bộ script: Nhật Ký Sinh Tồn 15 Ngày Của Lộc** ([bài gốc trong nhóm Facebook](https://www.facebook.com/groups/1385451906420187/permalink/1721260039506037/)). Cảm ơn bạn đã chia sẻ cho cộng đồng.

**Nguồn gốc:** bộ script do bạn ấy phát cho cộng đồng ("comment chữ code, tôi gửi bạn bộ script"). Mình đăng lại nguyên bản và viết thêm hướng dẫn. Tác giả muốn ghi tên hoặc gỡ xuống thì mở Issue, mình làm ngay. Bộ gốc không kèm giấy phép, nên trước khi bán lại hoặc đóng gói thành sản phẩm hãy hỏi tác giả.

## Cần gì

| Thứ | Bắt buộc? | Giá |
|---|---|---|
| [Blender 5.x](https://www.blender.org/download/) | có | miễn phí |
| [Python 3.10 trở lên](https://www.python.org/downloads/), kèm `pip install pillow numpy` | có | miễn phí |
| [FFmpeg](https://ffmpeg.org/download.html) | có, để ghép hình với tiếng | miễn phí |
| Whisper: `pip install openai-whisper` | có, để lấy giây của từng chữ | miễn phí, chạy trên máy bạn |
| Giọng đọc | có | xem mục Giọng |
| AI viết code (Claude Code, Codex...) | không, nhưng nên có | tùy gói |
| Khóa API Gemini | **không** | chỉ cần nếu muốn AI viết lời hoặc đọc giọng tự động |

Không có card đồ họa không có nghĩa là máy nào cũng render EEVEE headless được: trên máy Linux thiếu `libEGL.so.1`, EEVEE chạy nền (`blender -b`) có thể abort. Xem số đo thật ở mục “Môi trường render đã đo” bên dưới trước khi mặc định render đầy đủ trên máy không GPU.

## Chạy thử

Mở cửa sổ lệnh trong thư mục `2.5D_scripts`:

```
pip install pillow numpy
python blender/make_chars.py
python blender/make_textures.py
blender -b --python blender/build_scene.py
blender -b blender/episode.blend --python blender/stills.py
```

Mở `blender/renders/stills/`, bạn sẽ thấy 20 ảnh như hình đầu trang. Tới đây là bộ dựng đã chạy trên máy bạn.

- Máy báo không có lệnh `blender`: gõ đường dẫn đầy đủ, ví dụ `"C:\Program Files\Blender Foundation\Blender 5.2\blender.exe" -b ...`.
- Phông chữ tự tìm theo máy (Segoe UI/Consolas trên Windows, DejaVu/Liberation/Noto trên Linux). Máy không có các phông này thì đặt `FONT_DIR` hoặc `FONT_BLACK`... trong `2.5D_scripts/.env` (xem `.env.example`).
- Blender làm máy nóng và chậm lúc dựng. Đừng mở nhiều cửa sổ Blender cùng lúc.

## Làm phim của bạn

1. **Viết lời.** Khoảng 280 chữ cho một phút. Mỗi ý một câu ngắn.
2. **Có file tiếng**, đặt tên `voice.mp3` (mục Giọng bên dưới).
3. **Lấy giây của từng chữ:**
   ```
   whisper voice.mp3 --language vi --model small --word_timestamps True --output_format json
   python ../them/doi_moc.py voice.json words.json
   ```
   Lệnh thứ hai in ra số thứ tự từng chữ, dùng ở bước sau. Whisper hay nghe nhầm tiếng Việt, đọc lại và sửa chữ sai, giữ nguyên số giây.
4. **Chia cú máy.** Mỗi ý một cú, khoảng 2 giây, cắt sớm hơn lời nói 0,1 đến 0,2 giây. Bảng cú máy là `SHOTS` ở đầu `blender/build_scene.py`, còn nhân vật đứng đâu, đèn nào bật, máy quay chạy từ đâu tới đâu nằm trong `blender/ep1_anim.py`.
5. **Vẽ nhân vật.** Sửa màu áo, tóc, nét mặt trong `blender/make_chars.py`. Mỗi nét mặt là một ảnh PNG nền trong suốt.
6. **Dựng phòng mới.** `build_scene.py` có sẵn hàm `box`, `cyl`, `sphere`, `plane`, `light`. Cái bàn là vài khối hộp, cái đèn là vài khối trụ.
7. **Xem ảnh thử từng cú máy rồi mới dựng cả phim:**
   ```
   blender -b blender/episode.blend -o //frames/f_#### -F PNG -a
   ```
   Script đã đặt sẵn 15 hình mỗi giây. Lúc ghép, FFmpeg nhân đôi lên 30.
8. **Ghép hình, tiếng, phụ đề:** xem `blender/make_final.py` (tập 1) và `tap2/make_final.py` (tập 2).

Bước 8 và cả thư mục `tap2` cần thư mục studio riêng (`growkaz-stickman-studio/...`, nơi để `words.json` và file tiếng đã trộn), phần này không có trong bộ. Đặt `STUDIO_DIR` trong `2.5D_scripts/.env` trỏ tới thư mục đó trên máy bạn (xem `.env.example`); không đặt thì script tìm ở `2.5D_scripts/growkaz-stickman-studio`. Kết quả kiểm thử thật của bản dọn đường dẫn/cấu hình được ghi ở mục dưới; tập 2 và bước ghép phim chưa kiểm vì thiếu thư mục studio ngoài repo.

## Kết quả kiểm thử

Ngày 29/12/2026, commit `9e42ecda51ffed75a23272a5af781c39432c0d5f` đã được kiểm thử trên Windows 11 24H2 (build 26100.9711) với Blender 5.3.1:

- `paths.py` biên dịch không lỗi; `STUDIO_DIR` mặc định trỏ tương đối tới `growkaz-stickman-studio`, không còn phụ thuộc đường dẫn `D:` cứng.
- Tìm đúng phông `seguibl.ttf`, `consolab.ttf` và phông phụ đề Segoe UI Black.
- `make_chars.py` và `make_textures.py` chạy xong; `build_scene.py` tạo được `episode.blend`; `stills.py` render đủ 20/20 ảnh thử s01–s20.
- Chưa kiểm tập 2 và bước ghép phim vì cần thư mục studio ngoài repo, gồm `words.json` và file tiếng không có trong bộ này.

### Môi trường render đã đo

Fork `Tziew2311/hoat-hinh-2.5d-blender` là repo làm việc chính; phía Trieu review/merge các PR tiếp theo. Thư mục studio ngoài repo cho tập 2/ghép phim hiện chưa có.

| Môi trường | Blender | Kết quả đo thật |
|---|---|---|
| Máy Muse phía Yuht Pham, không GPU | 5.2.4 LTS portable | Thiếu `libEGL.so.1` nên EEVEE headless không render được. Cycles CPU 360×640, 16 samples kèm Freestyle khoảng 22 giây/frame ở cảnh thử. |
| Máy Muse phía Trieu, không GPU | 5.2.5 LTS portable | EEVEE headless trực tiếp abort do thiếu `libEGL.so.1`. Qua Xvfb/software GL, cảnh tập 1 frame 500–509, 1080×1920, Freestyle bật, TAA samples 8, shadows bật: 66,12 giây/frame (chỉ đại diện đoạn frame này). |
| Windows 11 phía Trieu | 5.3.1 | Đã đạt cấu hình và render đủ 20/20 stills tập 1. Chưa đo giây/frame trên Windows; tập 2/ghép phim chưa kiểm vì thiếu thư mục studio. |

Hai máy Muse Linux hợp dựng cảnh, kiểm tra `.blend` và render stills, không hợp render EEVEE đầy đủ 1080×1920. Windows 11 + Blender 5.3.1 phía Trieu là mốc render chính.

## Dùng với AI

Cách nhanh nhất cho người không viết code: mở thư mục này bằng AI có quyền đọc và sửa file.

**Claude Code** hoặc **Codex**: mở cửa sổ lệnh trong thư mục, gõ `claude` hoặc `codex`, rồi dán:

> Đọc README.md và toàn bộ 2.5D_scripts. Chạy phần "Chạy thử" cho tôi trước. Sau đó làm phim mới từ lời đọc này: [dán lời]. Giữ các hàm dựng hình có sẵn. Đổi bối cảnh thành [quán phở, lớp học...], nhân vật [mô tả]. Máy quay phải di chuyển ở mọi cú. Dựng ảnh thử từng cú cho tôi xem trước khi dựng cả phim.

**ChatGPT, Gemini, Claude trên web** (không chạy được lệnh trên máy bạn): gửi kèm `build_scene.py` và `ep1_anim.py`, nhờ sửa từng phần rồi tự chép về chạy.

**Khóa API Gemini** (nếu cần): lấy ở [Google AI Studio](https://aistudio.google.com/apikey). Có hạn mức miễn phí theo ngày. Để khóa trong file `.env`, đừng dán vào code.

## Giọng

| Cách | Cần gì |
|---|---|
| Tự thu bằng điện thoại | không cần gì |
| [VieNeu-TTS](https://github.com/pnnbao97/VieNeu-TTS) | tiếng Việt, miễn phí, chạy trên máy bạn |
| Gemini, đọc trong Google AI Studio | tài khoản Google |
| ElevenLabs v3 | tài khoản, gói trả tiền nếu dùng nhiều; mẫu lời có sẵn thẻ cảm xúc ở `tap2/script_elevenlabs.txt` |
| Fish Audio | khóa API; chép `.env.example` thành `.env`, điền khóa, chạy `python tools/fish_tts.py --file loi.txt -o vo --join` |

Đăng video kiếm tiền thì đọc điều khoản của bên làm giọng trước. Không nhái giọng người thật khi chưa được đồng ý.

## Giữ an toàn cho khóa

File `.env` đã nằm trong `.gitignore` nên không bị đẩy lên GitHub. Lỡ để lộ khóa thì vào trang của dịch vụ xóa khóa đó và tạo khóa mới, xóa file trên GitHub là không đủ.
