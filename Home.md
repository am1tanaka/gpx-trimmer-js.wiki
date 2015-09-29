# 機能
- とりあえずeTrex10に対応
- 指定の距離以下の点を平均化してまとめる
- 時間の範囲を指定して、範囲外のトラックデータを削除する
- 指定した時間の範囲がGPXよりも長い場合は、端のデータをコピーして指定した時間のトラックを追加
- trksegタグを取り去る
- browserifyで読み込めるモジュール形式にして、様々なプロジェクトに組み込めるようにする

# GPXサンプル
- トラックが分割している場合は、 trkseg タグで囲まれる
```
  <trkseg>
      <trkpt lat="35.7011644822" lon="139.7495442443">
        <ele>7.83</ele>
        <time>2015-09-25T23:31:54Z</time>
        <extensions>
          <gpxtpx:TrackPointExtension>
            <gpxtpx:cad>0</gpxtpx:cad>
          </gpxtpx:TrackPointExtension>
        </extensions>
      </trkpt>
      <trkpt lat="35.7010012865" lon="139.7498797718">
        <ele>-11.40</ele>
        <time>2015-09-25T23:32:17Z</time>
        <extensions>
          <gpxtpx:TrackPointExtension>
            <gpxtpx:cad>0</gpxtpx:cad>
          </gpxtpx:TrackPointExtension>
        </extensions>
      </trkpt>
:
```
