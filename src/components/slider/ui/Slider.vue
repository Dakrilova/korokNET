<script>
import slider1 from '@/assets/slider1.jpg';
import slider2 from '@/assets/slider2.jpg';
import slider3 from '@/assets/slider3.jpg';
import slider4 from '@/assets/slider4.jpg';

export default {
  name: 'SimpleSlider',

  data() {
    return {
      slides: [
        { image: slider1, text: 'Korok.NET' },
        { image: slider2, text: 'Курс по веб-дизайну' },
        { image: slider3, text: 'Курс по программированию' },
        { image: slider4, text: 'Курс по основам проектирования БД' },
      ],
      currentIndex: 0,
      intervalId: null,
    };
  },

  methods: {
    nextSlide() {
      this.currentIndex = (this.currentIndex + 1) % this.slides.length;
    },
    prevSlide() {
      this.currentIndex =
        (this.currentIndex - 1 + this.slides.length) % this.slides.length;
    },
  },

  mounted() {
    this.intervalId = setInterval(() => {
      this.nextSlide();
    }, 3000);
  },

  beforeUnmount() {
    if (this.intervalId) {
      clearInterval(this.intervalId);
    }
  },
};
</script>

<template>
  <div class="slider">
    <img
      class="slider-image"
      :src="slides[currentIndex].image"
      :alt="slides[currentIndex].text"
    />

    <div class="slider-caption">
      {{ slides[currentIndex].text }}
    </div>

    <button
      type="button"
      class="slider-button slider-button--prev"
      @click="prevSlide"
    >
      ‹
    </button>

    <button
      type="button"
      class="slider-button slider-button--next"
      @click="nextSlide"
    >
      ›
    </button>
  </div>
</template>

<style scoped>
.slider {
  width: 100%;
  max-width: 2560px;
  margin: 0 auto;
  overflow: hidden;
  position: relative;
}

.slider-image {
  width: 100%;
  display: block;
  object-fit: cover;
}

.slider-caption {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);

  padding: 12px 24px;
  border-radius: 999px;

  background: transparent;
  color: #ffffff;
  font-size: 24px;
  font-weight: 500;
  text-align: center;
  white-space: nowrap;
}

.slider-button {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 42px;
  height: 42px;
  border-radius: 50%;
  border: none;
  background: transparent;
  color: #ffffff;
  font-size: 26px;
  font-weight: 500;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition:  0.2s ease, transform 0.2s ease, opacity 0.2s ease;
}

.slider-button--prev {
  left: 14px;
}

.slider-button--next {
  right: 14px;
}

.slider-button:hover {
  background: rgba(0, 0, 0, 0.7);
  transform: translateY(-50%) scale(1.05);
  opacity: 0.95;
}

@media(max-width: 600px){
  .slider-caption {
  font-size: 18px;
}
}

@media(max-width: 485px){
  .slider-caption {
  font-size: 16px;
}
}
</style>