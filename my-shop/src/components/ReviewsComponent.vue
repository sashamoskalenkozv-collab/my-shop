<template>
  <section class="reviews">
    <div class="reviews-header">
      <div>
        <span class="eyebrow">Думки покупців</span>
        <h2>Відгуки</h2>
      </div>
      <span class="reviews-count">{{ reviews.length }} відгуків</span>
    </div>

    <div class="reviews-grid">
      <article
        v-for="(review, index) in reviews"
        :key="index"
        class="review-card"
      >
        <div class="review-top">
          <div class="avatar">{{ review.Name?.charAt(0) }}</div>
          <div>
            <h3>{{ review.Name }}</h3>
            <div class="rating" :aria-label="`Рейтинг ${review.Rating} з 5`">
              <span
                v-for="star in 5"
                :key="star"
                :class="{ active: star <= Number(review.Rating) }"
              >★</span>
            </div>
          </div>
        </div>

        <p class="comment">{{ review.Comment }}</p>
      </article>
    </div>
  </section>
</template>

<script>
import Papa from 'papaparse'

export default {
  data() {
    return {
      reviews: [],
    }
  },
  created() {
    const csvContent = `
Name,Rating,Comment
Іван,5,Дякую за швидку доставку
Ольга,5,Все супер! Буду замовляти ще
Андрій,5,"Обслуговування, як завжди - на висоті"
Марина,4,"Все чудово! Покупкою задоволена, але коробка була прим'ята."
Сергій,5,Рекомендую цей чудовий магазин усім!
Данило,5,Дуже демократичні ціни. Я завжди купую лише тут.
Матвій,5,"Дякую за подарунок до покупки - завжди радуєте приємними сюрпризами."
Анна,5,Дякую за чудові знижки
Раймонд,4,"Як завжди все кльово, але малий термін гарантії для годинника, хотілося б довше."
`

    Papa.parse(csvContent.trim(), {
      header: true,
      skipEmptyLines: true,
      complete: (result) => {
        this.reviews = result.data
      },
    })
  },
}
</script>

<style scoped>
.reviews {
  max-width: 1100px;
  margin: 0 auto;
}

.reviews-header {
  display: flex;
  align-items: end;
  justify-content: space-between;
  margin-bottom: 20px;
}

.eyebrow {
  color: #6c63ff;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

h2 {
  margin: 4px 0 0;
  color: #172033;
  font-size: 28px;
}

.reviews-count {
  padding: 8px 12px;
  border-radius: 999px;
  background: #fef2f2;
  color: #991b1b;
  font-size: 13px;
  font-weight: 700;
}

.reviews-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 16px;
}

.review-card {
  padding: 18px;
  border: 1px solid #e7eaf1;
  border-radius: 14px;
  background: #ffffff;
  box-shadow: 0 8px 24px rgba(23, 32, 51, 0.06);
  transition: 0.2s ease;
}

.review-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 12px 28px rgba(23, 32, 51, 0.1);
}

.review-top {
  display: flex;
  align-items: center;
  gap: 12px;
}

.avatar {
  display: grid;
  width: 44px;
  height: 44px;
  flex: 0 0 44px;
  place-items: center;
  border-radius: 50%;
  background: #172033;
  color: #ffffff;
  font-size: 18px;
  font-weight: 700;
}

h3 {
  margin: 0 0 4px;
  color: #172033;
  font-size: 16px;
}

.rating {
  display: flex;
  gap: 2px;
  color: #d7dbe4;
  font-size: 14px;
}

.rating .active {
  color: #f4b400;
}

.comment {
  margin: 14px 0 0;
  color: #b91c1c;
  line-height: 1.55;
}

@media (max-width: 600px) {
  .reviews-header {
    align-items: flex-start;
  }

  .reviews-grid {
    grid-template-columns: 1fr;
  }
}
</style>