---
# the default layout is 'page'
title: 友链
icon: fas fa-external-link-square
order: 5
comments: true
---

<style>
.friend-links {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1rem;
  margin: 1rem 0 2rem;
}

.friend-links a,
.friend-links a:hover {
  text-decoration: none !important;
  border-bottom: none !important;
}

.friend-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem 1.1rem;
  border: 1px solid #e9ecef;
  border-radius: 14px;
  background: #fff;
  transition: all 0.2s ease;
}

.friend-item:hover {
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.06);
  border-color: #d0d7de;
}

.friend-avatar {
  width: 52px;
  height: 52px;
  border-radius: 14px;
  object-fit: cover;
  flex-shrink: 0;
  border: 1px solid #eee;
}

.friend-info {
  min-width: 0;
  flex: 1;
}

.friend-name {
  display: inline-block;
  font-size: 1.05rem;
  text-decoration: none;
}

.friend-desc {
  margin: 0;
  color: #6c757d;
  font-size: 0.95rem;
  line-height: 1.5;
}

.friend-tip {
  margin-top: 2rem;
}

.friend-tip p {
  margin-bottom: 0.8rem;
}

.friend-tip pre {
  border-radius: 14px;
}

@media (max-width: 576px) {
  .friend-links {
    grid-template-columns: 1fr;
  }
}
</style>

<div class="friend-links">
  <div class="friend-item">
    <img class="friend-avatar" src="../assets/img/links.assets/翠翠.ico" alt="翠翠" />
    <div class="friend-info">
      <a class="friend-name" href="https://idealclover.top/" target="_blank" rel="noopener noreferrer">翠翠的博客</a>
      <p class="friend-desc">Stay simple, stay naive.</p>
    </div>
  </div>

  <div class="friend-item">
    <img class="friend-avatar" src="../assets/img/links.assets/毛若昕.png" alt="毛若昕" />
    <div class="friend-info">
      <a class="friend-name" href="https://maorx.cn/" target="_blank" rel="noopener noreferrer">毛若昕的个人主页</a>
      <p class="friend-desc">静水流深</p>
    </div>
  </div>

  <div class="friend-item">
    <img class="friend-avatar" src="../assets/img/links.assets/Sakiyary.jpg" alt="Sakiyary" />
    <div class="friend-info">
      <a class="friend-name" href="https://blog.sakiyary.cn/" target="_blank" rel="noopener noreferrer">Sakiyary 的小花房</a>
      <p class="friend-desc">夜黎间盛开</p>
    </div>
  </div>

  <div class="friend-item">
    <img class="friend-avatar" src="../assets/img/links.assets/水龙.png" alt="Sakiyary" />
    <div class="friend-info">
      <a class="friend-name" href="https://blog.sakiyary.cn/" target="_blank" rel="noopener noreferrer">水龙之魂的个人博客</a>
      <p class="friend-desc">傻卵二刺螈</p>
    </div>
  </div>

  <div class="friend-item">
    <img class="friend-avatar" src="../assets/img/links.assets/桓.jpg" alt="Sakiyary" />
    <div class="friend-info">
      <a class="friend-name" href="https://blog.sakiyary.cn/" target="_blank" rel="noopener noreferrer">EagleBear2002 的博客</a>
      <p class="friend-desc">这里必须根绝一切犹豫，<br/>这里任何怯懦都无济于事</p>
    </div>
  </div>

  <div class="friend-item">
    <img class="friend-avatar" src="../assets/img/links.assets/Xiaoxiao.jpg" alt="Xiaoxiao" />
    <div class="friend-info">
      <a class="friend-name" href="https://sxlin0.github.io/" target="_blank" rel="noopener noreferrer">宵宵的博客</a>
      <p class="friend-desc">一个慢慢生长的个人空间</p>
    </div>
  </div>
</div>

---

<div class="friend-tip">

欢迎互换友链，请在本页评论或发送邮件告知 ~

</div>

```yaml
site:  # 网站的名字
owner: # 您的名字
url:   # 您的网址
desc:  # 简短描述
image: # 一张图片，可以是 url
```

