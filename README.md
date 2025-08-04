# Planilha-de-Controle-financeiro-import React, { useState, useEffect } from 'react'; import { Card, CardContent } from '@/components/ui/card'; import { Button } from '@/components/ui/button'; import { BarChart, Bar, XAxis, YAxis, Tooltip, ResponsiveContainer } from 'recharts';

const categorias = ['Alimentação', 'Moradia', 'Transporte', 'Lazer', 'Educação', 'Saúde', 'Outros'];

export default function App() { const [receita, setReceita] = useState(0); const [gastos, setGastos] = useState([]); const [dividas, setDividas] = useState([]); const [metas, setMetas] = useState({});

useEffect(() => { const dadosSalvos = JSON.parse(localStorage.getItem('financas-mensal')) || {}; setReceita(dadosSalvos.receita || 0); setGastos(dadosSalvos.gastos || []); setDividas(dadosSalvos.dividas || []); setMetas(dadosSalvos.metas || {}); }, []);

useEffect(() => { localStorage.setItem('financas-mensal', JSON.stringify({ receita, gastos, dividas, metas })); }, [receita, gastos, dividas, metas]);

const adicionarGasto = (cat, valor) => { setGastos([...gastos, { cat, valor: parseFloat(valor) }]); };

const adicionarMeta = (cat, valor) => { setMetas({ ...metas, [cat]: parseFloat(valor) }); };

const totalPorCategoria = categorias.map(cat => { const total = gastos.filter(g => g.cat === cat).reduce((sum, g) => sum + g.valor, 0); return { categoria: cat, gasto: total, meta: metas[cat] || 0 }; });

const totalGastos = gastos.reduce((sum, g) => sum + g.valor, 0); const saldo = receita - totalGastos;

return ( <div className="p-4 text-white bg-black min-h-screen"> <h1 className="text-2xl font-bold mb-4">Vida Financeira Mensal</h1>

<Card className="mb-4 bg-gray-900">
    <CardContent>
      <label className="block mb-2">Receita mensal:</label>
      <input type="number" value={receita} onChange={e => setReceita(parseFloat(e.target.value))} className="w-full p-2 rounded bg-gray-800 text-white" />
    </CardContent>
  </Card>

  <Card className="mb-4 bg-gray-900">
    <CardContent>
      <h2 className="text-xl font-semibold mb-2">Adicionar Gasto</h2>
      <select id="categoria" className="w-full p-2 mb-2 rounded bg-gray-800 text-white">
        {categorias.map(cat => <option key={cat}>{cat}</option>)}
      </select>
      <input type="number" id="valorGasto" placeholder="Valor" className="w-full p-2 mb-2 rounded bg-gray-800 text-white" />
      <Button onClick={() => adicionarGasto(document.getElementById('categoria').value, document.getElementById('valorGasto').value)}>Adicionar</Button>
    </CardContent>
  </Card>

  <Card className="mb-4 bg-gray-900">
    <CardContent>
      <h2 className="text-xl font-semibold mb-2">Metas por Categoria</h2>
      {categorias.map(cat => (
        <div key={cat} className="mb-2">
          <label>{cat}:</label>
          <input type="number" value={metas[cat] || ''} onChange={e => adicionarMeta(cat, e.target.value)} className="w-full p-2 rounded bg-gray-800 text-white" />
        </div>
      ))}
    </CardContent>
  </Card>

  <Card className="mb-4 bg-gray-900">
    <CardContent>
      <h2 className="text-xl font-semibold">Resumo</h2>
      <p>Total gastos: R$ {totalGastos.toFixed(2)}</p>
      <p>Saldo restante: R$ {saldo.toFixed(2)}</p>
    </CardContent>
  </Card>

  <Card className="bg-gray-900">
    <CardContent>
      <h2 className="text-xl font-semibold mb-4">Comparativo por Categoria</h2>
      <ResponsiveContainer width="100%" height={300}>
        <BarChart data={totalPorCategoria}>
          <XAxis dataKey="categoria" stroke="#ccc" />
          <YAxis stroke="#ccc" />
          <Tooltip />
          <Bar dataKey="gasto" fill="#f87171" name="Gasto" />
          <Bar dataKey="meta" fill="#34d399" name="Meta" />
        </BarChart>
      </ResponsiveContainer>
    </CardContent>
  </Card>
</div>

); }

