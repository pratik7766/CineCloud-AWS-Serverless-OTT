# Media S3 object keys

media-bucket/
- videos/last-signal.mp4
- videos/monsoon-diaries.mp4
- videos/midnight-protocol.mp4
- posters/last-signal.svg
- posters/monsoon-diaries.svg
- posters/midnight-protocol.svg
- banners/

Store metadata in DynamoDB, not in S3 object names alone. Media bucket stays private. The public catalog does not expose videoKey.