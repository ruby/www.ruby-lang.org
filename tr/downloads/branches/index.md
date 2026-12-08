---
layout: page
title: "Ruby Bakım Dalları"
lang: tr
---

Bu sayfa çeşitli Ruby dallarının güncel bakım durumunu listeler.
{: .summary}

Belirli sürümler hakkında daha fazla bilgi için
[Sürümler sayfasına](../releases/) bakın.

Bu, Ruby dallarının ve bakım durumlarının ön listesidir.
Gösterilen tarihler, sürüm duyurularının veya EOL (destek sonu)
duyurularının İngilizce sürümlerinden çıkarılmıştır.

Ruby dalları ya da sürüm serileri aşağıdaki aşamalara ayrılır:

* **normal bakım** (hata düzeltme):
  Dal genel hata düzeltmeleri ve güvenlik düzeltmeleri alır.
* **eski sürüm bakımı** (güvenlik düzeltmesi ve seçilmiş hata düzeltmeleri):
  Dal güvenlik düzeltmelerini ve geriye taşınması gerektiğine karar
  verdiğimiz hata düzeltmelerini alır. Ruby 3.3.14'ten önce bu aşamanın
  adı güvenlik bakımıydı ve yalnızca güvenlik düzeltmeleri alıyordu.
* **eol** (destek sonu):
  Dal artık ruby-core ekibi tarafından desteklenmez ve hiçbir düzeltme
  almaz. Yeni bir yama sürümü yayınlanmayacaktır.

{% include branches-timeline.html %}

{% for branch in site.data.branches %}
### Ruby {{ branch.name }}

durum: {{ branch.status }}<br>
yayın tarihi: {{ branch.date }}<br>
normal bakım bitişi: {% if branch.security_maintenance_date %}{{ branch.security_maintenance_date }}{% else %}belirlenmedi{% endif %}<br>
EOL: {% if branch.eol_date %}{{ branch.eol_date }}{% else %}{% if branch.expected_eol_date %}{{ branch.expected_eol_date }} (öngörülen){% else %}belirlenmedi{% endif %}{% endif %}

{% endfor %}
