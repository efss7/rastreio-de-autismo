<template>
  <div class="w-full py-8 px-4">
    <div class="max-w-4xl mx-auto w-full">
      <div class="card animate-slide-up shadow-xl">
        <div class="card-header">
          <h2 class="text-2xl font-bold text-gray-900">Sobre a plataforma</h2>
        </div>

        <div class="card-body">
          <!-- Abas -->
          <div class="flex gap-2 border-b border-gray-200 mb-6" role="tablist">
            <button
              v-for="aba in abas"
              :key="aba.id"
              role="tab"
              :aria-selected="abaAtiva === aba.id"
              class="px-4 py-2 -mb-px font-semibold border-b-2 transition-colors"
              :class="abaAtiva === aba.id
                ? 'border-primary-600 text-primary-700'
                : 'border-transparent text-gray-500 hover:text-gray-800'"
              @click="abaAtiva = aba.id"
            >
              {{ aba.titulo }}
            </button>
          </div>

          <!-- Sobre a ferramenta -->
          <section v-if="abaAtiva === 'sobre'" class="space-y-4 text-gray-700 leading-relaxed">
            <p>
              Esta plataforma constitui uma versão digital do <em>Modified Checklist for Autism in Toddlers, Revised, with Follow-Up</em>
              (M-CHAT-R/F), instrumento de rastreio precoce do Transtorno do Espectro Autista (TEA), desenvolvido por
              Diana Robins, Deborah Fein e Marianne Barton (2009).
            </p>
            <p>
              A adaptação para o ambiente digital foi realizada tendo como referências a versão do M-CHAT-R disponibilizada na
              Caderneta da Criança, do Ministério da Saúde, as orientações do instrumento original e a tradução para o português
              brasileiro da entrevista de seguimento (Follow-Up), apresentada por Losapio et al. (2023).
            </p>
            <p>
              A plataforma foi desenvolvida como produto técnico-tecnológico da dissertação intitulada
              “Proposição de estratégia integrada para a qualificação do rastreio precoce do TEA na APS”, apresentada em 2026 ao
              Programa de Mestrado Profissional em Saúde da Família (PROFSAÚDE), da Universidade Federal da Bahia (UFBA).
            </p>
            <p>
              De caráter acadêmico, científico e assistencial, a plataforma foi desenvolvida sem fins lucrativos, com o objetivo de
              apoiar as equipes de Atenção Primária à Saúde na qualificação do rastreio precoce do TEA, contribuindo para a
              organização do cuidado e o fortalecimento do Sistema Único de Saúde (SUS).
            </p>

            <dl class="p-4 bg-gray-50 rounded-xl space-y-2 text-sm">
              <div><dt class="inline font-semibold text-gray-900">Concepção e desenvolvimento: </dt><dd class="inline">Larissa Cavalcante.</dd></div>
              <div><dt class="inline font-semibold text-gray-900">Programação e desenvolvimento tecnológico: </dt><dd class="inline">Eric Felipe Silva e Silva.</dd></div>
              <div><dt class="inline font-semibold text-gray-900">Orientação acadêmica: </dt><dd class="inline">Prof.ª Dr.ª Nília Prado.</dd></div>
              <div><dt class="inline font-semibold text-gray-900">Vinculação institucional: </dt><dd class="inline">PROFSAÚDE – Universidade Federal da Bahia (UFBA), 2026.</dd></div>
              <div><dt class="inline font-semibold text-gray-900">Direitos autorais do instrumento original: </dt><dd class="inline">© 2009 Robins, Fein, &amp; Barton.</dd></div>
            </dl>

            <p class="p-4 rounded-xl bg-warning-50 border border-warning-200 text-warning-900 text-sm">
              Esta ferramenta destina-se ao rastreio, não possui finalidade diagnóstica e não substitui a avaliação clínica
              realizada por profissionais de saúde.
            </p>
          </section>

          <!-- Referências bibliográficas -->
          <section v-else>
            <p class="text-gray-600 mb-4">
              Documentos oficiais e publicações científicas que fundamentaram a adaptação do M-CHAT-R/F para a plataforma digital, em ordem alfabética.
            </p>
            <ul class="space-y-5 text-sm text-gray-700">
              <li v-for="r in referencias" :key="r.citacao">
                <p>{{ r.citacao }}</p>
                <ul class="mt-2 space-y-1">
                  <li v-for="l in r.links" :key="l.url">
                    <a :href="l.url" target="_blank" rel="noopener noreferrer" class="text-primary-600 underline break-all">
                      {{ l.rotulo }}
                    </a>
                  </li>
                </ul>
              </li>
            </ul>
          </section>

          <div class="pt-6 mt-6 border-t border-gray-200">
            <button class="btn btn-outline px-8" @click="voltar">Voltar</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { referencias } from '../data/referencias'

const router = useRouter()
const abaAtiva = ref('sobre')

const abas = [
  { id: 'sobre', titulo: 'Sobre a ferramenta' },
  { id: 'referencias', titulo: 'Referências bibliográficas' }
]

function voltar() {
  if (window.history.length > 1) router.back()
  else router.push('/')
}
</script>
