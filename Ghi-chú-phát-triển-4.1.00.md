## Xóa thư mục không cần thiết

```php
nv_deletefile(NV_ROOTDIR . '/modules/video-clip/js', true);
```

## Thêm cấu hình

```sql
ALTER TABLE `nv4_vi_video_clip_clip` ADD `showcover` TINYINT(1) UNSIGNED NOT NULL DEFAULT '0' COMMENT 'Hiển thị/Ẩn ảnh mình họa làm ảnh bìa video' AFTER `comm`;
```