<style>
.publications { margin-top: 0; }

h1#publications, .archive > h1.page__title {
  margin-bottom: 0.35rem;
}

@media (min-width: 32rem) {
  h1#publications, .archive > h1.page__title {
    float: left;
    margin: 0 1rem 0 0;
  }

  .publications .primary-key {
    text-align: right;
    line-height: 1.9rem;
  }
}

.publications .primary-key {
  font-size: 0.84rem;
  color: #645e6a;
}

.publications .primary-mark {
  display: inline-block;
  width: 0.42rem;
  height: 0.42rem;
  margin: 0 0.23rem 0.11rem 0.1rem;
  vertical-align: middle;
  background: #76509a;
  transform: rotate(45deg);
}

.publications .title { position: relative; }
.publications .title .primary-mark {
  position: absolute;
  left: -1rem;
  top: 0.58rem;
  margin: 0;
}

@media (max-width: 700px) {
  .publications .title .primary-mark {
    left: -0.75rem;
    top: 0.6rem;
    width: 0.36rem;
    height: 0.36rem;
  }
}

.publications .pub-topic {
  display: flex;
  align-items: center;
  gap: 0.8em;
  margin: 2em 0 0.85em;
  color: #52316f;
  font-size: 1.35rem;
  line-height: 1.25;
}

.publications .pub-topic:first-of-type {
  margin-top: 0.85em;
}

.publications .pub-topic::after {
  content: "";
  flex: 1;
  height: 1px;
  background: #ddd4e7;
}

/* 容器布局：使用 Flexbox 实现垂直居中和对齐 */
.pub-row {
  display: flex;
  align-items: center; /* 垂直居中核心代码 */
  margin-bottom: 40px;
  gap: 30px; /* 稍微增加间距，因为图片变大了 */
}

/* 左侧图片区域 - 修改点：宽度增加到 300px */
.pub-img-col {
  flex: 0 0 300px; /* 宽度从 250px 改为 300px，高度会自动随之变大 */
  max-width: 300px;
  position: relative;
}

/* 图片样式 */
.teaser-img {
  width: 100%;
  height: auto; /* 高度自动，保持比例 */
  border-radius: 8px;
  box-shadow: 0 4px 8px rgba(0,0,0,0.1);
  transition: transform 0.2s ease;
  object-fit: cover;
}

.teaser-img:hover {
  transform: scale(1.02);
  box-shadow: 0 6px 12px rgba(0,0,0,0.15);
}

/* 右侧文字区域 */
.pub-text-col {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.title a,
.title .pub-title {
  font-size: 1.1rem;
  font-weight: 700;
  color: #333;
  text-decoration: none;
  line-height: 1.4;
}

.author {
  margin-top: 5px;
  font-size: 0.95rem;
  color: #555;
}

.pub-row .author strong {
  white-space: nowrap;
}

/* 按钮区域 */
.links {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 12px;
}

.press-links {
  display: flex;
  flex-wrap: wrap;
  gap: inherit;
}

/* 透明按钮样式 */
.btn-outline {
  font-family: inherit;
  line-height: 1.5;
  display: inline-block;
  padding: 4px 12px;
  font-size: 13px;
  font-weight: 500;
  color: #444;
  background-color: transparent;
  border: 1px solid #aaa;
  border-radius: 4px;
  text-decoration: none;
  white-space: nowrap;
  transition: all 0.2s ease-in-out;
}

.btn-outline:hover {
  color: #fff;
  background-color: #333;
  border-color: #333;
  text-decoration: none;
}

.btn-outline:disabled,
.btn-outline:disabled:hover {
  color: #777;
  background: transparent;
  border-color: #aaa;
  opacity: 0.72;
  cursor: not-allowed;
}

.pub-text-col { min-width: 0; }
@media (max-width: 700px) {
  .pub-row { flex-direction: column; align-items: stretch; gap: 18px; }
  .pub-img-col { flex: none; width: 300px; max-width: 100%; margin-inline: auto; }
}
</style>

{% include base_path %}

<div class="publications">
  <div class="primary-key"><span class="primary-mark" aria-hidden="true"></span> Selected major contributions</div>
{% assign topics = site.data.publications.main | map: 'topic' | uniq %}
{% for topic in topics %}
  <h3 class="pub-topic">{{ topic | escape }}</h3>
  <div class="bibliography">
  {% for link in site.data.publications.main %}
    {% if link.topic == topic %}
      {% include publication-row.html paper=link %}
    {% endif %}
  {% endfor %}
  </div>
{% endfor %}
</div>
