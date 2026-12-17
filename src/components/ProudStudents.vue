<template>
  <section id="results" class="proud-students section">
    <div class="container">
      <h2 class="section-title">🌟 Proud Student Achievements</h2>

      <div
        v-for="group in achievementGroups"
        :key="group.id"
        class="achievement-group"
      >
        <h3 class="achievement-group-title">{{ group.title }}</h3>
        <div class="achievements-carousel">
          <Swiper
            :modules="[Pagination, Navigation, Autoplay]"
            :slides-per-view="slidesPerView"
            :space-between="30"
            :pagination="{
              clickable: true,
              dynamicBullets: true,
            }"
            navigation
            :autoplay="{ delay: 2000, disableOnInteraction: false }"
            class="achievements-swiper"
          >
            <SwiperSlide
              v-for="(student, index) in group.students"
              :key="`${group.id}-${index}`"
            >
              <div class="student-card card">
                <span class="student-year" :aria-label="`Results ${student.year}`">
                  <span class="student-year__value">{{ student.year }}</span>
                </span>
                <div class="achievement-badge">
                  <span class="achievement-icon">🏆</span>
                </div>
                <div class="student-info">
                  <h4 class="student-name">{{ student.name }}</h4>
                  <p class="student-school">{{ student.school }}</p>
                  <div class="achievement-details">
                    <span class="achievement-text">{{ student.achievement }}</span>
                  </div>
                </div>
              </div>
            </SwiperSlide>
          </Swiper>
        </div>
      </div>

      <div class="results-cta">
        <h3 class="results-cta-title">Ready to See Your Own Improvement?</h3>
        <a
          href="https://wa.me/6591850641?text=Hi%20Teacher%20Karen%2C%20I%20would%20like%20to%20ask%20about%20tuition%20for%20my%20child."
          target="_blank"
          rel="noopener noreferrer"
          class="results-cta-btn"
        >
          Chat With Us
        </a>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { Swiper, SwiperSlide } from 'swiper/vue'
import { Pagination, Navigation, Autoplay } from 'swiper/modules'
import 'swiper/css'
import 'swiper/css/pagination'
import 'swiper/css/navigation'

import { STUDENT_ACHIEVEMENT_GROUPS } from '@/config/studentAchievements.js'

const achievementGroups = STUDENT_ACHIEVEMENT_GROUPS

const slidesPerView = ref(1)
onMounted(() => {
  const updateSlides = () => {
    slidesPerView.value = window.innerWidth > 1024 ? 3 : window.innerWidth > 768 ? 2 : 1
  }
  updateSlides()
  window.addEventListener('resize', updateSlides)
})
</script>

<style scoped>
.proud-students {
  background: var(--background-primary);
  position: relative;
}

.proud-students::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, rgba(255, 215, 0, 0.05) 0%, rgba(255, 153, 51, 0.05) 25%, rgba(255, 153, 153, 0.05) 50%, rgba(153, 204, 255, 0.05) 75%, rgba(255, 215, 0, 0.05) 100%);
  z-index: -1;
}

.achievement-group {
  margin-top: var(--spacing-3xl);
}

.achievement-group:first-of-type {
  margin-top: var(--spacing-2xl);
}

.achievement-group-title {
  margin: 0 0 var(--spacing-lg);
  text-align: center;
  font-size: clamp(1.15rem, 2.5vw, 1.4rem);
  font-weight: 700;
  color: var(--text-primary);
  letter-spacing: 0.02em;
}

.achievement-group-title::after {
  content: '';
  display: block;
  width: 3rem;
  height: 3px;
  margin: var(--spacing-sm) auto 0;
  border-radius: 2px;
  background: linear-gradient(90deg, var(--secondary-color), var(--accent-color));
}

.achievements-carousel {
  position: relative;
}

.achievements-swiper {
  padding: var(--spacing-lg) 0;
}

.student-card {
  background: white;
  border-radius: var(--radius-2xl);
  padding: var(--spacing-2xl);
  box-shadow: var(--shadow-lg);
  transition: all var(--transition-normal);
  border: 1px solid var(--border-color);
  height: 100%;
  display: flex;
  flex-direction: column;
  position: relative;
  overflow: hidden;
}

.student-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, var(--secondary-color), var(--accent-color));
  opacity: 0;
  transition: opacity var(--transition-normal);
}

.student-card:hover {
  transform: translateY(-8px);
  box-shadow: var(--shadow-xl);
}

.student-card:hover::before {
  opacity: 1;
}

.student-year {
  position: absolute;
  top: var(--spacing-md);
  right: var(--spacing-md);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.28rem 0.7rem;
  border-radius: 999px;
  z-index: 1;
  background: linear-gradient(
    135deg,
    rgba(255, 215, 0, 0.28) 0%,
    rgba(255, 153, 153, 0.14) 45%,
    rgba(153, 204, 255, 0.32) 100%
  );
  border: 1px solid rgba(255, 215, 0, 0.55);
  box-shadow:
    0 2px 8px rgba(255, 153, 51, 0.14),
    inset 0 1px 0 rgba(255, 255, 255, 0.65);
  transition:
    border-color var(--transition-normal),
    box-shadow var(--transition-normal),
    transform var(--transition-normal);
}

.student-year__value {
  font-family: var(--font-family-display);
  font-size: 0.72rem;
  font-weight: 800;
  letter-spacing: 0.06em;
  line-height: 1;
  background: linear-gradient(135deg, #c99000, var(--color-orange), var(--primary-color));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.student-card:hover .student-year {
  border-color: rgba(255, 153, 51, 0.5);
  box-shadow:
    0 3px 12px rgba(255, 153, 51, 0.22),
    inset 0 1px 0 rgba(255, 255, 255, 0.75);
  transform: translateY(-1px);
}

.achievement-badge {
  display: flex;
  justify-content: center;
  margin-bottom: var(--spacing-lg);
}

.achievement-icon {
  font-size: 2.5rem;
  background: linear-gradient(135deg, var(--secondary-color), var(--accent-color));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  filter: drop-shadow(0 2px 4px rgba(0, 0, 0, 0.1));
}

.student-info {
  text-align: center;
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.student-name {
  font-size: 1.3rem;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: var(--spacing-sm);
  background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.student-school {
  font-size: 0.95rem;
  color: var(--text-secondary);
  margin-bottom: var(--spacing-md);
  font-weight: 500;
}

.achievement-details {
  background: var(--background-accent);
  border-radius: var(--radius-lg);
  padding: var(--spacing-md);
  border: 1px solid var(--border-color);
}

.achievement-text {
  font-size: 1rem;
  color: var(--text-primary);
  font-weight: 600;
  line-height: 1.5;
}

/* Custom Swiper Styles */
:deep(.swiper-pagination) {
  bottom: 0;
}

:deep(.swiper-pagination-bullet) {
  width: 10px;
  height: 10px;
  background: var(--border-color);
  opacity: 1;
  transition: all var(--transition-normal);
}

:deep(.swiper-pagination-bullet-active) {
  background: var(--secondary-color);
  transform: scale(1.3);
}

:deep(.swiper-button-next),
:deep(.swiper-button-prev) {
  color: var(--secondary-color);
  background: rgba(255, 255, 255, 0.9);
  width: 50px;
  height: 50px;
  border-radius: 50%;
  box-shadow: var(--shadow-md);
  transition: all var(--transition-normal);
}

:deep(.swiper-button-next:hover),
:deep(.swiper-button-prev:hover) {
  background: white;
  transform: scale(1.1);
  box-shadow: var(--shadow-lg);
}

:deep(.swiper-button-next::after),
:deep(.swiper-button-prev::after) {
  font-size: 1.2rem;
  font-weight: bold;
}

/* Responsive Design */
@media (max-width: 768px) {
  .achievements-carousel {
    margin-top: var(--spacing-2xl);
  }

  .student-card {
    padding: var(--spacing-xl);
  }

  .student-name {
    font-size: 1.2rem;
  }

  .achievement-text {
    font-size: 0.95rem;
  }
}

.results-cta {
  margin-top: var(--spacing-2xl);
  text-align: center;
}

.results-cta-title {
  margin: 0 0 var(--spacing-md);
  font-size: clamp(1.1rem, 2.5vw, 1.35rem);
  font-weight: 700;
  color: var(--text-primary);
}

.results-cta-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: var(--spacing-md) var(--spacing-xl);
  border-radius: 16px;
  font-size: 1rem;
  font-weight: 600;
  text-decoration: none;
  color: var(--text-primary);
  background: linear-gradient(135deg, #e6d5f5, #d4c5e8);
  border: 1px solid rgba(153, 204, 255, 0.25);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  transition: transform var(--transition-normal), box-shadow var(--transition-normal);
}

.results-cta-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.1);
}

@media (max-width: 480px) {
  .student-card {
    padding: var(--spacing-lg);
  }

  .achievement-icon {
    font-size: 2rem;
  }

  .student-name {
    font-size: 1.1rem;
  }
}
</style>
