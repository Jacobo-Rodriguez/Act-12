<template>
  <div class="card">
    <div class="card-glow"></div>

    <div class="card-image">
      <img :src="icon_url" alt="Chuck Norris">
    </div>

    <div class="card-content">
      <p>{{ value }}</p>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    icon_url: String,
    value: String
  }
}
</script>

<style scoped>
.card {
  position: relative;
  border-radius: 20px;
  overflow: hidden;

  /* Glass effect */
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(12px);

  border: 1px solid rgba(255, 255, 255, 0.08);

  box-shadow: 0 20px 40px rgba(0,0,0,0.5);

  transition: all 0.4s ease;

  animation: fadeInUp 0.6s ease;

  display: flex;
  flex-direction: column;
}

.card-glow {
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at 50% 0%, rgba(99,102,241,0.25), transparent 70%);
  opacity: 0;
  transition: opacity 0.4s ease;
}

.card:hover {
  transform: translateY(-12px) scale(1.03);
  box-shadow: 0 30px 60px rgba(0,0,0,0.7);
  font-weight: bold;
}

.card:hover .card-glow {
  opacity: 1;   
}

.card-image {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 30px;
  background: linear-gradient(135deg, rgba(56,189,248,0.15), rgba(168,85,247,0.15));
}

.card-image img {
  width: 400px;
  height: 300px;
  object-fit: contain;

  transition: all 0.4s ease;
  filter: drop-shadow(0 10px 15px rgba(0,0,0,0.6));
}

.card:hover img {
  transform: scale(1.15) rotate(3deg);
}

.card-content {
  padding: 25px;
  text-align: center;
}

.card-content p {
  font-size: 15px;
  line-height: 1.7;
  color: #e5e7eb;
}

.card::before {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: 20px;
  padding: 1px;
  background: linear-gradient(120deg, transparent, rgba(99,102,241,0.5), transparent);
  -webkit-mask:
    linear-gradient(#000 0 0) content-box,
    linear-gradient(#000 0 0);
  -webkit-mask-composite: xor;
          mask-composite: exclude;
  opacity: 0;
  transition: opacity 0.4s;
}

.card:hover::before {
  opacity: 1;
}
</style>