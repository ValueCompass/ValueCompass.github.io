<template>
  <div>
    <!-- Latest News -->
    <div>
      <ul class="posts-news">
        <li v-for="(post, index) in posts" :key="index">
          <a
            :ref="(element) => setCardLinkRef(element, index)"
            :tabindex="index === currentIndex ? 0 : -1"
            :href="'https://valuecompass.github.io/Research' + post.permalink"
            @focus="handleCardFocus(index)"
            @keydown="handleCardKeydown($event, index)"
          >
            <div class="img-div">
              <div>
                <img :src="getAssetsFile('posts/' + post.image)" alt="" />
              </div>
            </div>
            <div class="bottom">
              <h4 class="article__title">
                {{ post.title }}
              </h4>

              <div class="article-tags">
                <div class="article-tags__box">
                  <template v-for="(tag, index) in post.tags" :key="index">
                    <a :href="'https://valuecompass.github.io/Research/' + tag" class="article__tag">{{ tag }}</a>
                  </template>
                </div>
              </div>
              <div class="article__date">
                <span
                  ><time datetime="{{ post.date }}">{{
                    dayjs(post.date).format("MMM D, YYYY")
                  }}</time></span
                >
              </div>
            </div>
          </a>
        </li>
      </ul>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from "vue";
// element-plus 集成的 dayjs 默认也安装了 dayjs 插件，所以相关插件可以直接使用
import { dayjs } from "element-plus";
console.log(dayjs("2012-2-2").format("MMMM D,YYYY"));
const getAssetsFile = (url: any) => {
  return new URL(`../../assets/${url}`, import.meta.url).href;
};
const cardLinkRefs = ref<HTMLElement[]>([]);
const currentIndex = ref(0);

const setCardLinkRef = (element: unknown, index: number) => {
  if (!(element instanceof HTMLElement)) {
    return;
  }

  cardLinkRefs.value[index] = element;
};

const handleCardFocus = (index: number) => {
  currentIndex.value = index;
};

const moveFocus = (index: number) => {
  if (!posts.value.length) {
    return;
  }

  let nextIndex = index;

  if (nextIndex < 0) {
    nextIndex = posts.value.length - 1;
  }

  if (nextIndex >= posts.value.length) {
    nextIndex = 0;
  }

  const currentElement = cardLinkRefs.value[currentIndex.value];
  const nextElement = cardLinkRefs.value[nextIndex];

  if (!nextElement) {
    return;
  }

  if (currentElement) {
    currentElement.tabIndex = -1;
  }

  nextElement.tabIndex = 0;
  nextElement.focus();
  currentIndex.value = nextIndex;
};

const handleCardKeydown = (event: KeyboardEvent, index: number) => {
  if (event.key === "ArrowDown" || event.key === "ArrowRight") {
    event.preventDefault();
    moveFocus(index + 1);
    return;
  }

  if (event.key === "ArrowUp" || event.key === "ArrowLeft") {
    event.preventDefault();
    moveFocus(index - 1);
  }
};

const posts = ref([
  // {
  //   title:
  //     "Embedding an Ethical Mind - Aligning Text-to-Image Synthesis via Lightweight Value Optimization",
  //   date: "2024-10-16",
  //   image: "basic_value_space.png",
  //   tags: ["alignment"],
  //   permalink: "/text2image_alignment",
  // },
  // {
  //   title:
  //     "Elephant in the Room - Unveiling the Impact of Reward Model Quality in Alignment",
  //   date: "2024-09-26",
  //   image: "reward_model_quality.png",
  //   tags: ["analysis"],
  //   permalink: "/reward_model_quality",
  // },
  // {
  //   title:
  //     "Raising the Bar - Investigating the Values of Large Language Models via Generative Evolving Testing",
  //   date: "2024-07-20",
  //   image: "evolving_test.png",
  //   tags: ["evaluation"],
  //   permalink: "/generative_evolving_test",
  // },
  
  {
    title:
      "Whose Values Are Generated? Measuring Visual Value Leakage in Multilingual Text-to-Image Generation",
    date: "2026-11-03",
    image: "visual_value_leakage.png",
    tags: ["evaluation", "analysis"],
    permalink: "/visual_value_leakage",
  },
  {
    title:
      "Whose Values, Which Contexts, and What Signals? Grounding Cultural Value Alignment with Re3Culture",
    date: "2026-10-30",
    image: "re3culture.png",
    tags: ["alignment", "dataset"],
    permalink: "/re3culture",
  },
  {
    title:
      "Validity-Aware Assessment of LLM Value Orientation via Subset Item Response Theory",
    date: "2026-10-29",
    image: "validity_aware_value_assessment.jpg",
    tags: ["evaluation", "analysis"],
    permalink: "/validity_aware_value_assessment",
  },
]);
</script>
<style scoped lang="scss">
.posts-news {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  li {
    width: calc(33.3% - 21px);
    border-radius: 1em;
    overflow: hidden;
    border: 1px solid #d9d9d9;
    background: #f9f9f9;

    box-sizing: border-box;
    margin-bottom: 2.25em;
    transition: all .2s;
    &>a{
      display: block;
    }
    .img-div {
      padding: 1.19em 1.625em;
      background: #ffffff;
    }
    img {
      width: 100%;
    }
    .bottom {
      padding: 1.635em;
      color: #333;
      .article__title {
        text-overflow: ellipsis;
        font-size: 1.25em;
        font-style: normal;
        font-weight: 600;
        line-height: 120%; /* 24px */
        min-height: 3.6em;
      }

      .article-tags__box {
        margin: 0.75em 0;
        .article__tag {
          display: inline-block;
          padding: 0.43em 0.86em;
          color: #004f8f;
          font-size: 0.875em;
          font-style: normal;
          font-weight: 400;
          text-transform: capitalize;
          background: rgba(233, 233, 233, 1);
          margin-right: 2em;
        }
      }
      .article__date {
        time {
          color: #6e6e6e;
          font-size: 1em;
          font-style: normal;
          font-weight: 400;
          line-height: 1.5;
        }
      }
    }

    &:hover{
      box-shadow: 0px 0px 12px 0px rgba(0, 0, 0, 0.25);
      .article__title{
        color: #004F8F;
      }
    }

    &:focus-within {
      box-shadow: 0px 0px 12px 0px rgba(0, 79, 143, 1);
      border-color: #004f8f;
    }

    & > a:focus-visible {
      outline: 3px solid #004f8f;
      outline-offset: 2px;
    }
  }
}

@media (max-width: 767px) {
  .posts-news {
    display: block;

    li {
      width: 100%;

      .bottom {
        padding: 1.25em;

        .article-tags__box {
          display: flex;
          flex-wrap: wrap;
          gap: 0.5em;

          .article__tag {
            max-width: 100%;
            margin-right: 0;
            overflow-wrap: anywhere;
          }
        }
      }
    }
  }
}
</style>
