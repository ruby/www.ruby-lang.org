---
layout: page
title: "Ruby Sürümleri"
lang: tr
---

Bu sayfa tek tek Ruby sürümlerini listeler.
{: .summary}

Çeşitli Ruby dallarının güncel bakım durumu hakkında bilgi için
[Dallar sayfasına](../branches/) bakın.

### Sürüm numarasına göre Ruby sürümleri

Bu, Ruby sürümlerinin bir listesidir.
Gösterilen tarihler, sürüm duyurularının İngilizce sürümlerinin yayın
tarihlerine karşılık gelir ve kaynak arşivlerinin gerçek oluşturulma
tarihlerinden farklı olabilir.

<table class="release-list">
<tr>
<th>Sürüm</th>
<th>Yayın Tarihi</th>
<th>İndirme Bağlantısı</th>
<th>Sürüm Notları</th>
</tr>
{% assign releases = site.data.releases | reverse | sort: "date" | reverse %}
{% for release in releases %}
<tr>
<td>Ruby {{ release.version }}</td>
<td>{{ release.date }}</td>
<td><a href="{{ release.url.gz }}">indir</a></td>
<td><a href="{{ release.post }}">devamı...</a></td>
</tr>{% endfor %}
</table>
