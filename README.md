

## Mô tả dự án

Dự án này là **web app Flask** phục vụ môn **Xử lý tín hiệu số (DSP501.7)**, cho phép người dùng tải lên file âm thanh và thực hiện 2 chức năng chính:

- **BSS (Blind Source Separation) – tách nguồn**: tách **giọng hát (vocals)** và **nhạc nền (music)** từ một file audio hỗn hợp.
- **Denoise – lọc nhiễu hội thoại**: giảm **nhiễu nền** để thu được **giọng nói sạch hơn** (đồng thời xuất thêm track “noise” ước lượng).

Sau khi xử lý, server trả về **2 file WAV** để tải xuống (giọng/vocals và nhạc/noise).

## Tính năng

- **Upload audio** và chọn chế độ xử lý:
  - **`bss`**: tách vocals/music.
  - **`denoise`**: lọc nhiễu, xuất voice/noise.
- **Trả về link tải file kết quả** qua API JSON.

## Thuật toán / kỹ thuật chính (tóm tắt)

Các bước nằm trong `processing.py`:

- **BSS / tách giọng - nhạc**:
  - STFT + **HPSS** (`librosa.decompose.hpss`) để tách harmonic/percussive
  - **ICA (FastICA)** để tối ưu phân tách
  - **Spectral Masking** để giảm phần nhạc còn lẫn trong giọng
  - **Wavelet denoise** + **lọc thông cao/thông thấp**
  - **Normalize** và xuất WAV

- **Denoise / lọc nhiễu hội thoại**:
  - **Spectral gating** (`noisereduce`)
  - **Wavelet denoise**
  - **High-pass filter**
  - Ước lượng “noise only” bằng phép trừ thích ứng (đơn giản)

## Cách chạy

### 1) Cài dependencies

```bash
pip install -r requirements.txt
```

### 2) Chạy server

```bash
python app.py
```

Mặc định Flask chạy ở chế độ debug. Mở trình duyệt và truy cập trang index (route `/`).

## API endpoints (backend)

- **`GET /`**: trang giao diện.
- **`POST /upload`**: upload file và xử lý.
  - Form-data:
    - **`audio_file`**: file audio
    - **`mode`**: `bss` hoặc `denoise`
  - Response JSON (ví dụ):
    - `{"vocal": "/download/<id>_vocals.wav", "music": "/download/<id>_music.wav"}`
- **`GET /download/<filename>`**: tải file kết quả trong thư mục `outputs/`.
- **`POST /record`**: nhận file ghi âm (`recorded_audio`) và lưu vào `uploads/` (hiện tại chỉ lưu, chưa auto xử lý).

## Cấu trúc thư mục

- **`app.py`**: Flask server + routing upload/download.
- **`processing.py`**: toàn bộ pipeline tách nguồn & lọc nhiễu.
- **`uploads/`**: file người dùng upload/ghi âm.
- **`outputs/`**: file kết quả sau xử lý (WAV).
- **`templates/`**: giao diện HTML (`index.html`, `result.html`).
- **`static/`**: file tĩnh + một số audio mẫu đã xử lý.

## Ghi chú

- Input có thể là nhiều định dạng audio, nhưng **output luôn là WAV**.
- Chất lượng tách/lọc phụ thuộc mạnh vào dữ liệu đầu vào (tạp âm, nhạc nền mạnh, reverb, v.v.).
