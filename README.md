# sfx-meme

Bộ SFX và meme dùng chung cho các pipeline video KimQ: Zalo giả lập (công ty, sinh viên, Nón Lá, phỏng vấn) và top comment "Phóng Viên Sợi Chỉ".

`manifest.json` liệt kê từng file kèm loại, dung lượng, thời lượng, kích thước và gợi ý dùng.

## Cấu trúc

| Thư mục | Nội dung |
|---|---|
| `sfx/` | SFX đã chuẩn hóa sang WAV, gọi theo tên (vd. `vine`, `bruh`) |
| `sfx/source-mp3/` | Bản MP3 gốc tải từ UseSounds, trước khi chuẩn hóa |
| `ui/` | Âm thanh giao diện: pop, whoosh, gõ phím iPhone, gửi tin |
| `music/` | Nhạc nền |
| `memes/` | Meme GIF (lặp) và MP4 dài 3,5–4,5s (phát trọn một lượt), không có tiếng |

## SFX

| File | Thời lượng | Dùng khi |
|---|---|---|
| `amongus.wav` | 4.37s | Among Us role reveal: báo hiệu sắp làm trò (target locked) |
| `bruh.wav` | 0.79s | Bruh: bất lực, cạn lời |
| `buzzer.wav` | 1.1s | Buzzer: sai, bị bác bỏ |
| `correct.wav` | 1.19s | Correct Answer GameShow: trả lời đúng |
| `crickets.wav` | 2.6s | Crickets: im lặng ngượng ngùng |
| `ding.wav` | 1.6s | Ding: báo kết quả, tin vui |
| `dundun.wav` | 3.5s | Dun Dun Dunnn: sắp lộ bí mật |
| `error.wav` | 0.91s | Error: lỗi logic, não đứng hình |
| `gun.wav` | 1.23s | Gunshot: nổi nóng, mắng dồn dập |
| `pipe.wav` | 2.2s | Metal Pipe Falling: nhận ra mình sai |
| `punch.wav` | 1.17s | Punch: nhấn mạnh câu gắt |
| `scratch.wav` | 0.9s | Record scratch: câu bất ngờ, khựng lại |
| `thud.wav` | 1.14s | Instagram thud: cú đáp trả ngắn, gây sốc |
| `vine.wav` | 1.17s | Vine Boom: punchline, bằng chứng quyết định |
| `violin.wav` | 3.2s | Sad Violin: than khổ |
| `yippee.wav` | 2.21s | YIPPEE: vui sai thời điểm |

## UI

| File | Thời lượng | Dùng khi |
|---|---|---|
| `bubble-pop.mp3` | 0.48s | Pop bubble (mascot nói) |
| `key_delete.wav` | 0.02s | Gõ phím iPhone (xóa) |
| `key_letter.wav` | 0s | Gõ phím iPhone (chữ) |
| `key_mod.wav` | 0.02s | Gõ phím iPhone (shift/space) |
| `pop_7e9Is8L.mp3` | 0.29s | Pop khi đổi thẻ comment |
| `snd_send.wav` | 0.46s | Gửi tin nhắn |
| `whoosh-transition.mp3` | 1s | Whoosh chuyển cảnh, meme hiện |

## Nhạc nền

| File | Thời lượng | Dùng khi |
|---|---|---|
| `bg_music_117bpm.wav` | 32.82s | Nhạc nền top comment, 117 BPM |
| `hopeful.wav` | 11.73s | Nhạc hy vọng |
| `tension.wav` | 5s | Nhạc căng thẳng |

## Meme

| File | Thời lượng | Dùng khi |
|---|---|---|
| `coffin_dance.mp4` | 4.53s · 400×224 | Coffin dance: đám tang, ra đi |
| `confused_01.gif` | 0.8s · 462×480 | Ngơ ngác |
| `crying_man.mp4` | 4.53s · 472×480 | Người đàn ông khóc |
| `dead_inside.mp4` | 4s · 480×210 | Michael Scott "I am dead inside" |
| `deadpan_01.gif` | 1.87s · 336×480 | Nhìn trân trân, cạn lời |
| `deadpan_cat.gif` | 1.94s · 480×480 | Mèo nhìn trân trân |
| `facepalm_laugh.mp4` | 3.53s · 480×384 | Ôm mặt cười |
| `nick_young.gif` | 2.14s · 268×274 | Nick Young ??? (confused) |
| `omg_cat.mp4` | 4.2s · 480×480 | Mèo OMG (sốc) |
| `pablo_sad.gif` | 3.6s · 480×480 | Pablo buồn, cô đơn |
| `pepe_cry.mp4` | 4.27s · 480×480 | Pepe khóc |
| `pray_hands.mp4` | 4.53s · 372×310 | Chắp tay cầu nguyện |
| `rock_eyebrow.gif` | 1.2s · 480×476 | The Rock nhướn mày (nghi ngờ) |
| `shocked_01.gif` | 7.94s · 480×480 | Sững người, sốc |
| `sideeye_01.gif` | 1.34s · 220×253 | Liếc mắt nghi ngờ |
| `stanley_stare.gif` | 1.8s · 250×173 | Stanley nhìn camera (awkward) |
| `travolta.gif` | 4.27s · 480×270 | John Travolta nhìn quanh ngơ ngác |

## Gợi ý phối hợp

- Sếp nổi nóng: `gun` hoặc `punch` + rung màn hình.
- KimQ Agent phản đòn: `vine` + punch zoom + im lặng ngắn.
- Cạn lời: `bruh` hoặc `crickets`. Nhận ra mình sai: `pipe`.
- Top comment: `pop` khi đổi thẻ, `whoosh` khi meme hiện. Mỗi comment dùng một SFX, punchline cuối dùng `vine` hoặc `thud`.

## Dùng trong pipeline top-comment

Trong file episode, đặt `"meme": "coffin_dance.mp4"` và `"sfx": "vine"`, hoặc dạng đầy đủ `{"name": "violin", "at": "meme", "delay": 0.4, "vol": 0.4}`.

## Bản quyền

SFX lấy từ UseSounds. Meme lấy từ GIPHY và các nguồn meme phổ biến. Repo **chưa kiểm tra quyền sử dụng**. Một số âm và hình bắt nguồn từ phim, chương trình truyền hình hoặc nội dung có bản quyền. Hãy tự kiểm tra trước khi dùng cho nội dung thương mại hoặc quảng cáo thương hiệu.
