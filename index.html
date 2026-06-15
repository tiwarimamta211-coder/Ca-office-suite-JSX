import React, { useState, useEffect, useMemo } from 'react';
import {
  LayoutDashboard, Users, Calculator, Percent, FileSpreadsheet,
  ClipboardList, Receipt, FileCheck2, Search, Plus, Trash2,
  CheckCircle2, Circle, Download, AlertCircle, IndianRupee, Menu, X
} from 'lucide-react';

const STORAGE_KEY = 'ca-suite-data-v1';

const emptyData = {
  clients: [],
  tasks: [],
  tallyEntries: [],
  filingChecklists: {},
};

const NAV = [
  { id: 'dashboard', label: 'Dashboard', icon: LayoutDashboard },
  { id: 'clients', label: 'Clients', icon: Users },
  { id: 'gst', label: 'GST Tools', icon: Receipt },
  { id: 'tds', label: 'TDS Calculator', icon: Percent },
  { id: 'itax', label: 'Income Tax', icon: Calculator },
  { id: 'tasks', label: 'Tasks & Due Dates', icon: ClipboardList },
  { id: 'tally', label: 'Tally Export', icon: FileSpreadsheet },
  { id: 'filing', label: 'GST Filing', icon: FileCheck2 },
];

function inr(n) {
  const num = Number(n) || 0;
  return '₹' + num.toLocaleString('en-IN', { maximumFractionDigits: 2 });
}

function uid() {
  return Math.random().toString(36).slice(2, 10);
}

/* ===================== SIDEBAR / NAV ===================== */

function Sidebar({ active, setActive, mobileOpen, setMobileOpen }) {
  return (
    <>
      {/* Desktop sidebar */}
      <div className="hidden md:flex md:flex-col md:w-60 md:shrink-0 bg-slate-900 text-slate-300 min-h-screen sticky top-0">
        <div className="px-5 py-6 border-b border-slate-800">
          <div className="flex items-center gap-2">
            <div className="w-9 h-9 rounded-lg bg-emerald-500 flex items-center justify-center text-slate-900 font-bold text-sm">CA</div>
            <div>
              <div className="text-white font-semibold text-sm leading-tight">CA Office Suite</div>
              <div className="text-xs text-slate-500">All-in-one workspace</div>
            </div>
          </div>
        </div>
        <nav className="flex-1 py-3">
          {NAV.map(item => {
            const Icon = item.icon;
            const isActive = active === item.id;
            return (
              <button
                key={item.id}
                onClick={() => setActive(item.id)}
                className={
                  "w-full flex items-center gap-3 px-5 py-3 text-sm transition-colors border-l-2 " +
                  (isActive
                    ? "bg-slate-800 text-white border-emerald-500"
                    : "border-transparent text-slate-400 hover:text-white hover:bg-slate-800/60")
                }
              >
                <Icon size={17} />
                <span>{item.label}</span>
              </button>
            );
          })}
        </nav>
        <div className="px-5 py-4 border-t border-slate-800 text-xs text-slate-500">
          Data syncs to shared workspace storage.
        </div>
      </div>

      {/* Mobile top bar */}
      <div className="md:hidden sticky top-0 z-20 bg-slate-900 text-white flex items-center justify-between px-4 py-3">
        <div className="flex items-center gap-2">
          <div className="w-8 h-8 rounded-lg bg-emerald-500 flex items-center justify-center text-slate-900 font-bold text-xs">CA</div>
          <span className="font-semibold text-sm">CA Office Suite</span>
        </div>
        <button onClick={() => setMobileOpen(!mobileOpen)} className="p-1">
          {mobileOpen ? <X size={20} /> : <Menu size={20} />}
        </button>
      </div>
      {mobileOpen && (
        <div className="md:hidden bg-slate-900 text-slate-300 pb-2">
          {NAV.map(item => {
            const Icon = item.icon;
            const isActive = active === item.id;
            return (
              <button
                key={item.id}
                onClick={() => { setActive(item.id); setMobileOpen(false); }}
                className={
                  "w-full flex items-center gap-3 px-5 py-3 text-sm " +
                  (isActive ? "bg-slate-800 text-white" : "text-slate-400")
                }
              >
                <Icon size={17} />
                <span>{item.label}</span>
              </button>
            );
          })}
        </div>
      )}
    </>
  );
}

/* ===================== DASHBOARD ===================== */

function Dashboard({ data, setActive }) {
  const pendingTasks = data.tasks.filter(t => !t.done);
  const today = new Date();
  const dueSoon = pendingTasks.filter(t => {
    if (!t.dueDate) return false;
    const d = new Date(t.dueDate);
    const diff = (d - today) / (1000 * 60 * 60 * 24);
    return diff <= 7 && diff >= -3650;
  });
  const filingCount = Object.keys(data.filingChecklists).length;

  const cards = [
    { label: 'Total Clients', value: data.clients.length, icon: Users, color: 'text-emerald-600 bg-emerald-50', go: 'clients' },
    { label: 'Pending Tasks', value: pendingTasks.length, icon: ClipboardList, color: 'text-amber-600 bg-amber-50', go: 'tasks' },
    { label: 'Due in 7 Days', value: dueSoon.length, icon: AlertCircle, color: 'text-red-600 bg-red-50', go: 'tasks' },
    { label: 'GST Filing Trackers', value: filingCount, icon: FileCheck2, color: 'text-indigo-600 bg-indigo-50', go: 'filing' },
  ];

  return (
    <div>
      <h2 className="text-xl font-bold text-slate-900 mb-1">Dashboard</h2>
      <p className="text-sm text-slate-500 mb-6">Quick overview of your CA office workspace.</p>

      <div className="grid grid-cols-2 md:grid-cols-4 gap-3 mb-8">
        {cards.map(c => {
          const Icon = c.icon;
          return (
            <button
              key={c.label}
              onClick={() => setActive(c.go)}
              className="bg-white border border-slate-200 rounded-xl p-4 text-left hover:border-emerald-300 hover:shadow-sm transition-all"
            >
              <div className={"w-9 h-9 rounded-lg flex items-center justify-center mb-3 " + c.color}>
                <Icon size={18} />
              </div>
              <div className="text-2xl font-bold text-slate-900 font-mono">{c.value}</div>
              <div className="text-xs text-slate-500 mt-1">{c.label}</div>
            </button>
          );
        })}
      </div>

      <div className="grid md:grid-cols-2 gap-4">
        <div className="bg-white border border-slate-200 rounded-xl p-5">
          <h3 className="font-semibold text-slate-900 mb-3 text-sm">Upcoming / Overdue Tasks</h3>
          {pendingTasks.length === 0 ? (
            <p className="text-sm text-slate-500">No pending tasks. Add some from the Tasks &amp; Due Dates module.</p>
          ) : (
            <ul className="space-y-2">
              {pendingTasks.slice(0, 5).map(t => (
                <li key={t.id} className="flex items-center justify-between text-sm border-b border-slate-100 pb-2 last:border-0 last:pb-0">
                  <span className="text-slate-700">{t.title}</span>
                  <span className="text-slate-400 font-mono text-xs">{t.dueDate || '—'}</span>
                </li>
              ))}
            </ul>
          )}
        </div>

        <div className="bg-white border border-slate-200 rounded-xl p-5">
          <h3 className="font-semibold text-slate-900 mb-3 text-sm">Quick Links</h3>
          <div className="grid grid-cols-2 gap-2">
            {NAV.filter(n => n.id !== 'dashboard').map(n => {
              const Icon = n.icon;
              return (
                <button
                  key={n.id}
                  onClick={() => setActive(n.id)}
                  className="flex items-center gap-2 text-sm text-slate-600 bg-slate-50 hover:bg-emerald-50 hover:text-emerald-700 rounded-lg px-3 py-2 transition-colors"
                >
                  <Icon size={15} />
                  {n.label}
                </button>
              );
            })}
          </div>
        </div>
      </div>
    </div>
  );
}

/* ===================== CLIENTS ===================== */

function Clients({ data, update }) {
  const [form, setForm] = useState({ name: '', gstin: '', pan: '', phone: '', email: '', status: 'Active' });
  const [search, setSearch] = useState('');

  const addClient = () => {
    if (!form.name.trim()) return;
    update({ clients: [...data.clients, { ...form, id: uid() }] });
    setForm({ name: '', gstin: '', pan: '', phone: '', email: '', status: 'Active' });
  };

  const removeClient = (id) => {
    update({ clients: data.clients.filter(c => c.id !== id) });
  };

  const filtered = data.clients.filter(c =>
    (c.name + c.gstin + c.pan).toLowerCase().includes(search.toLowerCase())
  );

  return (
    <div>
      <h2 className="text-xl font-bold text-slate-900 mb-1">Clients</h2>
      <p className="text-sm text-slate-500 mb-6">Manage your CA office client list.</p>

      <div className="bg-white border border-slate-200 rounded-xl p-5 mb-6">
        <h3 className="font-semibold text-slate-900 text-sm mb-3">Add New Client</h3>
        <div className="grid md:grid-cols-3 gap-3">
          <input className="border border-slate-300 rounded-lg px-3 py-2 text-sm" placeholder="Client / Business Name"
            value={form.name} onChange={e => setForm({ ...form, name: e.target.value })} />
          <input className="border border-slate-300 rounded-lg px-3 py-2 text-sm font-mono" placeholder="GSTIN"
            value={form.gstin} onChange={e => setForm({ ...form, gstin: e.target.value.toUpperCase() })} />
          <input className="border border-slate-300 rounded-lg px-3 py-2 text-sm font-mono" placeholder="PAN"
            value={form.pan} onChange={e => setForm({ ...form, pan: e.target.value.toUpperCase() })} />
          <input className="border border-slate-300 rounded-lg px-3 py-2 text-sm" placeholder="Phone"
            value={form.phone} onChange={e => setForm({ ...form, phone: e.target.value })} />
          <input className="border border-slate-300 rounded-lg px-3 py-2 text-sm" placeholder="Email"
            value={form.email} onChange={e => setForm({ ...form, email: e.target.value })} />
          <select className="border border-slate-300 rounded-lg px-3 py-2 text-sm"
            value={form.status} onChange={e => setForm({ ...form, status: e.target.value })}>
            <option>Active</option>
            <option>Inactive</option>
            <option>Onboarding</option>
          </select>
        </div>
        <button onClick={addClient} className="mt-3 flex items-center gap-2 bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-medium px-4 py-2 rounded-lg transition-colors">
          <Plus size={15} /> Add Client
        </button>
      </div>

      <div className="bg-white border border-slate-200 rounded-xl overflow-hidden">
        <div className="p-4 border-b border-slate-100">
          <div className="relative">
            <Search size={15} className="absolute left-3 top-1/2 -translate-y-1/2 text-slate-400" />
            <input className="w-full border border-slate-300 rounded-lg pl-9 pr-3 py-2 text-sm" placeholder="Search by name, GSTIN or PAN"
              value={search} onChange={e => setSearch(e.target.value)} />
          </div>
        </div>
        <div className="overflow-x-auto">
          <table className="w-full text-sm">
            <thead>
              <tr className="text-left text-slate-500 text-xs uppercase tracking-wide bg-slate-50">
                <th className="px-4 py-2">Name</th>
                <th className="px-4 py-2">GSTIN</th>
                <th className="px-4 py-2">PAN</th>
                <th className="px-4 py-2">Contact</th>
                <th className="px-4 py-2">Status</th>
                <th className="px-4 py-2"></th>
              </tr>
            </thead>
            <tbody>
              {filtered.length === 0 && (
                <tr><td colSpan="6" className="px-4 py-6 text-center text-slate-400">No clients yet. Add your first client above.</td></tr>
              )}
              {filtered.map(c => (
                <tr key={c.id} className="border-t border-slate-100">
                  <td className="px-4 py-2 font-medium text-slate-800">{c.name}</td>
                  <td className="px-4 py-2 font-mono text-xs text-slate-600">{c.gstin || '—'}</td>
                  <td className="px-4 py-2 font-mono text-xs text-slate-600">{c.pan || '—'}</td>
                  <td className="px-4 py-2 text-slate-600">
                    <div>{c.phone}</div>
                    <div className="text-xs text-slate-400">{c.email}</div>
                  </td>
                  <td className="px-4 py-2">
                    <span className={
                      "text-xs px-2 py-1 rounded-full font-medium " +
                      (c.status === 'Active' ? 'bg-emerald-50 text-emerald-700' :
                        c.status === 'Onboarding' ? 'bg-amber-50 text-amber-700' : 'bg-slate-100 text-slate-500')
                    }>{c.status}</span>
                  </td>
                  <td className="px-4 py-2 text-right">
                    <button onClick={() => removeClient(c.id)} className="text-slate-400 hover:text-red-500">
                      <Trash2 size={15} />
                    </button>
                  </td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      </div>
    </div>
  );
}

/* ===================== GST TOOLS ===================== */

const HSN_DATA = [
  { code: '998314', desc: 'IT consulting and support services', rate: 18 },
  { code: '998313', desc: 'IT design and development services', rate: 18 },
  { code: '998311', desc: 'Management consulting services', rate: 18 },
  { code: '998596', desc: 'Advertising services', rate: 18 },
  { code: '998361', desc: 'Advertising agency services', rate: 18 },
  { code: '998431', desc: 'On-line content / digital services', rate: 18 },
  { code: '998433', desc: 'Web hosting services', rate: 18 },
  { code: '997212', desc: 'Rental/leasing of commercial property', rate: 18 },
  { code: '9954', desc: 'Construction services', rate: 18 },
  { code: '8471', desc: 'Computers & laptops', rate: 18 },
  { code: '8517', desc: 'Mobile phones', rate: 18 },
  { code: '4820', desc: 'Notebooks, registers, stationery', rate: 18 },
  { code: '9401', desc: 'Furniture (chairs, tables etc.)', rate: 18 },
  { code: '6109', desc: 'T-shirts and garments (cotton)', rate: 5 },
  { code: '4901', desc: 'Printed books', rate: 0 },
  { code: '1006', desc: 'Rice', rate: 0 },
  { code: '2106', desc: 'Food preparations, not elsewhere specified', rate: 18 },
  { code: '998599', desc: 'Other support services, n.e.c.', rate: 18 },
];

function EligibilityChecker() {
  const [stateCat, setStateCat] = useState('normal');
  const [supplyType, setSupplyType] = useState('services');
  const [turnover, setTurnover] = useState('');
  const [flags, setFlags] = useState({
    interstate: false, ecomSeller: false, ecomOperator: false,
    casual: false, rcm: false, agentIsd: false, voluntary: false,
  });

  const threshold = useMemo(() => {
    if (stateCat === 'special') return supplyType === 'goods' ? 2000000 : 1000000;
    return supplyType === 'goods' ? 4000000 : 2000000;
  }, [stateCat, supplyType]);

  const result = useMemo(() => {
    const t = Number(turnover) || 0;
    const reasons = [];
    if (flags.interstate) reasons.push('Inter-state taxable supplies — generally compulsory registration regardless of turnover.');
    if (flags.ecomSeller) reasons.push('Supplying goods via an e-commerce operator — compulsory registration.');
    if (flags.ecomOperator) reasons.push('Operating as an e-commerce operator collecting TCS — compulsory registration.');
    if (flags.casual) reasons.push('Casual / Non-Resident Taxable Person — compulsory registration before supply.');
    if (flags.rcm) reasons.push('Liable under Reverse Charge Mechanism — compulsory registration.');
    if (flags.agentIsd) reasons.push('Agent / Input Service Distributor / TDS-TCS deductor — compulsory registration.');
    if (t >= threshold) reasons.push(`Turnover ${inr(t)} has crossed the applicable threshold of ${inr(threshold)}.`);

    if (reasons.length > 0) return { verdict: 'Mandatory', color: 'red', reasons };
    if (flags.voluntary) return {
      verdict: 'Voluntary registration option',
      color: 'amber',
      reasons: [`Turnover ${inr(t)} is below threshold ${inr(threshold)} and no compulsory condition applies.`, 'Voluntary registration chosen — allows ITC claim and GST invoicing, but adds return-filing compliance.']
    };
    return {
      verdict: 'Not required currently',
      color: 'green',
      reasons: [`Turnover ${inr(t)} is below threshold ${inr(threshold)}.`, 'No compulsory-registration condition applies. Monitor turnover and conditions going forward.']
    };
  }, [turnover, threshold, flags]);

  const checks = [
    ['interstate', 'Inter-state supply of goods/services'],
    ['ecomSeller', 'Sells via e-commerce operator (goods)'],
    ['ecomOperator', 'Is an e-commerce operator (collects TCS)'],
    ['casual', 'Casual / Non-Resident Taxable Person'],
    ['rcm', 'Liable to pay tax under Reverse Charge (RCM)'],
    ['agentIsd', 'Agent / Input Service Distributor / TDS-TCS deductor'],
    ['voluntary', 'Wants voluntary registration'],
  ];

  return (
    <div className="grid md:grid-cols-2 gap-4">
      <div className="bg-white border border-slate-200 rounded-xl p-5 space-y-4">
        <div>
          <label className="text-xs font-medium text-slate-500 block mb-1">State Category</label>
          <select className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm" value={stateCat} onChange={e => setStateCat(e.target.value)}>
            <option value="normal">Normal Category State</option>
            <option value="special">Special Category State</option>
          </select>
        </div>
        <div>
          <label className="text-xs font-medium text-slate-500 block mb-1">Supply Type</label>
          <select className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm" value={supplyType} onChange={e => setSupplyType(e.target.value)}>
            <option value="goods">Goods only</option>
            <option value="services">Services only</option>
            <option value="both">Both</option>
          </select>
        </div>
        <div>
          <label className="text-xs font-medium text-slate-500 block mb-1">Aggregate Annual Turnover (₹)</label>
          <input type="number" className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm font-mono" placeholder="e.g. 2500000"
            value={turnover} onChange={e => setTurnover(e.target.value)} />
        </div>
        <div className="space-y-2">
          {checks.map(([key, label]) => (
            <label key={key} className="flex items-center gap-2 text-sm text-slate-600 bg-slate-50 rounded-lg px-3 py-2 cursor-pointer">
              <input type="checkbox" className="accent-emerald-600" checked={flags[key]} onChange={e => setFlags({ ...flags, [key]: e.target.checked })} />
              {label}
            </label>
          ))}
        </div>
      </div>

      <div className="bg-white border border-slate-200 rounded-xl p-5">
        <div className={
          "rounded-lg px-4 py-3 mb-4 font-semibold text-sm " +
          (result.color === 'red' ? 'bg-red-50 text-red-700' :
            result.color === 'amber' ? 'bg-amber-50 text-amber-700' : 'bg-emerald-50 text-emerald-700')
        }>
          {result.verdict}
        </div>
        <div className="text-xs text-slate-500 mb-3 font-mono">Applicable threshold: {inr(threshold)}</div>
        <ul className="space-y-2">
          {result.reasons.map((r, i) => (
            <li key={i} className="text-sm text-slate-600 flex gap-2">
              <span className="text-emerald-600">›</span>{r}
            </li>
          ))}
        </ul>
      </div>
    </div>
  );
}

function ReturnSummary() {
  const RATES = [0, 5, 12, 18, 28];
  const [values, setValues] = useState({ 0: '', 5: '', 12: '', 18: '', 28: '' });
  const [mode, setMode] = useState('intra');
  const [itc, setItc] = useState('');

  let totalTaxable = 0, totalTax = 0;
  const rows = RATES.map(r => {
    const v = Number(values[r]) || 0;
    const tax = v * r / 100;
    totalTaxable += v;
    totalTax += tax;
    return { rate: r, value: v, tax };
  });
  const itcVal = Number(itc) || 0;
  const netPayable = Math.max(totalTax - itcVal, 0);

  return (
    <div className="bg-white border border-slate-200 rounded-xl p-5">
      <div className="flex flex-wrap items-center justify-between gap-3 mb-4">
        <h3 className="font-semibold text-slate-900 text-sm">Outward Supply Tax Summary</h3>
        <div className="flex gap-2">
          <button onClick={() => setMode('intra')} className={"text-xs px-3 py-1.5 rounded-full font-medium " + (mode === 'intra' ? 'bg-emerald-600 text-white' : 'bg-slate-100 text-slate-600')}>Intra-state (CGST+SGST)</button>
          <button onClick={() => setMode('inter')} className={"text-xs px-3 py-1.5 rounded-full font-medium " + (mode === 'inter' ? 'bg-emerald-600 text-white' : 'bg-slate-100 text-slate-600')}>Inter-state (IGST)</button>
        </div>
      </div>

      <div className="overflow-x-auto">
        <table className="w-full text-sm">
          <thead>
            <tr className="text-left text-xs uppercase text-slate-500 bg-slate-50">
              <th className="px-3 py-2">Rate</th>
              <th className="px-3 py-2">Taxable Value (₹)</th>
              {mode === 'intra' ? (
                <>
                  <th className="px-3 py-2">CGST</th>
                  <th className="px-3 py-2">SGST</th>
                </>
              ) : (
                <th className="px-3 py-2">IGST</th>
              )}
              <th className="px-3 py-2">Total Tax</th>
            </tr>
          </thead>
          <tbody>
            {rows.map(row => (
              <tr key={row.rate} className="border-t border-slate-100">
                <td className="px-3 py-2 font-mono">{row.rate}%</td>
                <td className="px-3 py-2">
                  <input type="number" className="w-28 border border-slate-300 rounded px-2 py-1 text-sm font-mono"
                    value={values[row.rate]} onChange={e => setValues({ ...values, [row.rate]: e.target.value })} />
                </td>
                {mode === 'intra' ? (
                  <>
                    <td className="px-3 py-2 font-mono text-slate-600">{inr(row.tax / 2)}</td>
                    <td className="px-3 py-2 font-mono text-slate-600">{inr(row.tax / 2)}</td>
                  </>
                ) : (
                  <td className="px-3 py-2 font-mono text-slate-600">{inr(row.tax)}</td>
                )}
                <td className="px-3 py-2 font-mono font-medium text-slate-800">{inr(row.tax)}</td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>

      <div className="grid sm:grid-cols-3 gap-3 mt-4">
        <div className="bg-slate-50 rounded-lg p-3">
          <div className="text-xs text-slate-500">Total Taxable Value</div>
          <div className="font-mono font-semibold text-slate-800">{inr(totalTaxable)}</div>
        </div>
        <div className="bg-slate-50 rounded-lg p-3">
          <div className="text-xs text-slate-500">Total Output Tax</div>
          <div className="font-mono font-semibold text-slate-800">{inr(totalTax)}</div>
        </div>
        <div className="bg-slate-50 rounded-lg p-3">
          <div className="text-xs text-slate-500 mb-1">ITC Available</div>
          <input type="number" className="w-full border border-slate-300 rounded px-2 py-1 text-sm font-mono"
            value={itc} onChange={e => setItc(e.target.value)} />
        </div>
      </div>

      <div className="mt-3 bg-emerald-50 text-emerald-800 rounded-lg px-4 py-3 font-semibold text-sm">
        Net Tax Payable (after ITC): {inr(netPayable)}
      </div>
    </div>
  );
}

function HsnFinder() {
  const [q, setQ] = useState('');
  const filtered = HSN_DATA.filter(h => (h.code + ' ' + h.desc).toLowerCase().includes(q.toLowerCase()));
  return (
    <div className="bg-white border border-slate-200 rounded-xl p-5">
      <h3 className="font-semibold text-slate-900 text-sm mb-3">HSN / SAC Code Reference</h3>
      <div className="relative mb-3">
        <Search size={15} className="absolute left-3 top-1/2 -translate-y-1/2 text-slate-400" />
        <input className="w-full border border-slate-300 rounded-lg pl-9 pr-3 py-2 text-sm" placeholder="Search by code or description"
          value={q} onChange={e => setQ(e.target.value)} />
      </div>
      <div className="overflow-x-auto">
        <table className="w-full text-sm">
          <thead>
            <tr className="text-left text-xs uppercase text-slate-500 bg-slate-50">
              <th className="px-3 py-2">Code</th>
              <th className="px-3 py-2">Description</th>
              <th className="px-3 py-2">GST Rate</th>
            </tr>
          </thead>
          <tbody>
            {filtered.map(h => (
              <tr key={h.code} className="border-t border-slate-100">
                <td className="px-3 py-2 font-mono text-slate-700">{h.code}</td>
                <td className="px-3 py-2 text-slate-600">{h.desc}</td>
                <td className="px-3 py-2 font-mono text-slate-700">{h.rate}%</td>
              </tr>
            ))}
            {filtered.length === 0 && (
              <tr><td colSpan="3" className="px-3 py-4 text-center text-slate-400">No matches found.</td></tr>
            )}
          </tbody>
        </table>
      </div>
      <p className="text-xs text-slate-400 mt-3">Reference list only — always confirm exact HSN/SAC classification for invoicing with official CBIC tables.</p>
    </div>
  );
}

function GstTools() {
  const [tab, setTab] = useState('eligibility');
  const tabs = [
    { id: 'eligibility', label: 'Eligibility Checker' },
    { id: 'summary', label: 'Return Summary' },
    { id: 'hsn', label: 'HSN Finder' },
  ];
  return (
    <div>
      <h2 className="text-xl font-bold text-slate-900 mb-1">GST Tools</h2>
      <p className="text-sm text-slate-500 mb-4">Registration eligibility, return tax summary and HSN reference.</p>
      <div className="flex gap-2 mb-4">
        {tabs.map(t => (
          <button key={t.id} onClick={() => setTab(t.id)}
            className={"text-sm px-4 py-2 rounded-lg font-medium transition-colors " + (tab === t.id ? 'bg-slate-900 text-white' : 'bg-white border border-slate-200 text-slate-600')}>
            {t.label}
          </button>
        ))}
      </div>
      {tab === 'eligibility' && <EligibilityChecker />}
      {tab === 'summary' && <ReturnSummary />}
      {tab === 'hsn' && <HsnFinder />}
    </div>
  );
}

/* ===================== TDS CALCULATOR ===================== */

const TDS_SECTIONS = [
  { code: '194C', desc: 'Payment to Contractors', rates: { 'Individual/HUF': 1, 'Others': 2 }, threshold: '₹30,000 single / ₹1,00,000 annual' },
  { code: '194J', desc: 'Professional / Technical Fees', rates: { 'Standard': 10 }, threshold: '₹30,000 annual' },
  { code: '194H', desc: 'Commission / Brokerage', rates: { 'Standard': 5 }, threshold: '₹15,000 annual' },
  { code: '194I', desc: 'Rent (Land / Building / Furniture)', rates: { 'Standard': 10 }, threshold: '₹2,40,000 annual' },
  { code: '194A', desc: 'Interest other than on securities', rates: { 'Standard': 10 }, threshold: '₹40,000 annual (₹50,000 senior citizen)' },
  { code: '194Q', desc: 'Purchase of Goods', rates: { 'Standard': 0.1 }, threshold: '₹50,00,000 annual purchase from one seller' },
  { code: '194O', desc: 'E-commerce Operator Payments to Participants', rates: { 'Standard': 1 }, threshold: '₹5,00,000 annual (individual/HUF)' },
  { code: '194D', desc: 'Insurance Commission', rates: { 'Standard': 5 }, threshold: '₹15,000 annual' },
  { code: '194-IB', desc: 'Rent by Individual / HUF (not under audit)', rates: { 'Standard': 5 }, threshold: '₹50,000 per month' },
];

function TdsCalculator() {
  const [sectionCode, setSectionCode] = useState('194C');
  const [subRate, setSubRate] = useState('Individual/HUF');
  const [amount, setAmount] = useState('');
  const [panAvailable, setPanAvailable] = useState(true);

  const section = TDS_SECTIONS.find(s => s.code === sectionCode);
  const rateKeys = Object.keys(section.rates);
  const effectiveSubRate = rateKeys.includes(subRate) ? subRate : rateKeys[0];
  const baseRate = section.rates[effectiveSubRate];
  const rate = panAvailable ? baseRate : 20;
  const amt = Number(amount) || 0;
  const tds = amt * rate / 100;
  const net = amt - tds;

  return (
    <div>
      <h2 className="text-xl font-bold text-slate-900 mb-1">TDS Calculator</h2>
      <p className="text-sm text-slate-500 mb-6">Quick TDS rate lookup and deduction calculation for common sections.</p>

      <div className="grid md:grid-cols-2 gap-4">
        <div className="bg-white border border-slate-200 rounded-xl p-5 space-y-4">
          <div>
            <label className="text-xs font-medium text-slate-500 block mb-1">TDS Section</label>
            <select className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm" value={sectionCode}
              onChange={e => { setSectionCode(e.target.value); setSubRate(Object.keys(TDS_SECTIONS.find(s => s.code === e.target.value).rates)[0]); }}>
              {TDS_SECTIONS.map(s => <option key={s.code} value={s.code}>{s.code} — {s.desc}</option>)}
            </select>
            <p className="text-xs text-slate-400 mt-1">Threshold: {section.threshold}</p>
          </div>

          {rateKeys.length > 1 && (
            <div>
              <label className="text-xs font-medium text-slate-500 block mb-1">Payee Type</label>
              <select className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm" value={effectiveSubRate} onChange={e => setSubRate(e.target.value)}>
                {rateKeys.map(k => <option key={k} value={k}>{k} ({section.rates[k]}%)</option>)}
              </select>
            </div>
          )}

          <div>
            <label className="text-xs font-medium text-slate-500 block mb-1">Payment Amount (₹)</label>
            <input type="number" className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm font-mono" placeholder="e.g. 100000"
              value={amount} onChange={e => setAmount(e.target.value)} />
          </div>

          <label className="flex items-center gap-2 text-sm text-slate-600">
            <input type="checkbox" className="accent-emerald-600" checked={panAvailable} onChange={e => setPanAvailable(e.target.checked)} />
            Payee has provided a valid PAN
          </label>
          {!panAvailable && (
            <p className="text-xs text-amber-600 flex items-center gap-1"><AlertCircle size={13} /> Without PAN, TDS is deducted at 20% (higher of applicable rate or 20%) under Section 206AA.</p>
          )}
        </div>

        <div className="bg-white border border-slate-200 rounded-xl p-5">
          <h3 className="font-semibold text-slate-900 text-sm mb-4">Calculation</h3>
          <div className="space-y-3">
            <div className="flex justify-between text-sm"><span className="text-slate-500">Section</span><span className="font-mono">{section.code}</span></div>
            <div className="flex justify-between text-sm"><span className="text-slate-500">Applicable Rate</span><span className="font-mono">{rate}%</span></div>
            <div className="flex justify-between text-sm"><span className="text-slate-500">Payment Amount</span><span className="font-mono">{inr(amt)}</span></div>
            <div className="h-px bg-slate-100" />
            <div className="flex justify-between text-sm font-semibold text-red-600"><span>TDS to Deduct</span><span className="font-mono">{inr(tds)}</span></div>
            <div className="flex justify-between text-sm font-semibold text-emerald-700"><span>Net Payment to Payee</span><span className="font-mono">{inr(net)}</span></div>
          </div>
          <p className="text-xs text-slate-400 mt-4">Rates exclude surcharge/cess where applicable to non-residents. Verify current rates with the Income Tax Act before filing.</p>
        </div>
      </div>
    </div>
  );
}

/* ===================== INCOME TAX CALCULATOR ===================== */

function computeNewRegimeTax(taxableIncome) {
  const slabs = [
    [400000, 0], [800000, 0.05], [1200000, 0.10], [1600000, 0.15],
    [2000000, 0.20], [2400000, 0.25], [Infinity, 0.30],
  ];
  let tax = 0, prev = 0;
  for (const [limit, rate] of slabs) {
    if (taxableIncome > prev) {
      tax += (Math.min(taxableIncome, limit) - prev) * rate;
      prev = limit;
    } else break;
  }
  // Section 87A rebate: full rebate if taxable income <= 12,00,000
  if (taxableIncome <= 1200000) tax = 0;
  return tax;
}

function computeOldRegimeTax(taxableIncome) {
  const slabs = [
    [250000, 0], [500000, 0.05], [1000000, 0.20], [Infinity, 0.30],
  ];
  let tax = 0, prev = 0;
  for (const [limit, rate] of slabs) {
    if (taxableIncome > prev) {
      tax += (Math.min(taxableIncome, limit) - prev) * rate;
      prev = limit;
    } else break;
  }
  if (taxableIncome <= 500000) tax = 0;
  return tax;
}

function IncomeTaxCalculator() {
  const [regime, setRegime] = useState('new');
  const [income, setIncome] = useState('');
  const [deductions, setDeductions] = useState('');
  const [salaried, setSalaried] = useState(true);

  const gross = Number(income) || 0;
  const ded = regime === 'old' ? (Number(deductions) || 0) : 0;
  const stdDed = salaried ? (regime === 'new' ? 75000 : 50000) : 0;
  const taxable = Math.max(gross - ded - stdDed, 0);
  const baseTax = regime === 'new' ? computeNewRegimeTax(taxable) : computeOldRegimeTax(taxable);
  const cess = baseTax * 0.04;
  const totalTax = baseTax + cess;

  return (
    <div>
      <h2 className="text-xl font-bold text-slate-900 mb-1">Income Tax Calculator</h2>
      <p className="text-sm text-slate-500 mb-6">FY 2025-26 — Old vs New Tax Regime (individuals below 60 years).</p>

      <div className="grid md:grid-cols-2 gap-4">
        <div className="bg-white border border-slate-200 rounded-xl p-5 space-y-4">
          <div className="flex gap-2">
            <button onClick={() => setRegime('new')} className={"flex-1 text-sm py-2 rounded-lg font-medium " + (regime === 'new' ? 'bg-emerald-600 text-white' : 'bg-slate-100 text-slate-600')}>New Regime</button>
            <button onClick={() => setRegime('old')} className={"flex-1 text-sm py-2 rounded-lg font-medium " + (regime === 'old' ? 'bg-emerald-600 text-white' : 'bg-slate-100 text-slate-600')}>Old Regime</button>
          </div>

          <div>
            <label className="text-xs font-medium text-slate-500 block mb-1">Gross Annual Income (₹)</label>
            <input type="number" className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm font-mono" placeholder="e.g. 1200000"
              value={income} onChange={e => setIncome(e.target.value)} />
          </div>

          {regime === 'old' && (
            <div>
              <label className="text-xs font-medium text-slate-500 block mb-1">Deductions (80C, 80D, HRA etc.)</label>
              <input type="number" className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm font-mono" placeholder="e.g. 150000"
                value={deductions} onChange={e => setDeductions(e.target.value)} />
            </div>
          )}

          <label className="flex items-center gap-2 text-sm text-slate-600">
            <input type="checkbox" className="accent-emerald-600" checked={salaried} onChange={e => setSalaried(e.target.checked)} />
            Salaried (apply standard deduction of {regime === 'new' ? '₹75,000' : '₹50,000'})
          </label>
        </div>

        <div className="bg-white border border-slate-200 rounded-xl p-5">
          <h3 className="font-semibold text-slate-900 text-sm mb-4">Tax Computation ({regime === 'new' ? 'New' : 'Old'} Regime)</h3>
          <div className="space-y-3">
            <div className="flex justify-between text-sm"><span className="text-slate-500">Gross Income</span><span className="font-mono">{inr(gross)}</span></div>
            <div className="flex justify-between text-sm"><span className="text-slate-500">Standard Deduction</span><span className="font-mono">- {inr(stdDed)}</span></div>
            {regime === 'old' && <div className="flex justify-between text-sm"><span className="text-slate-500">Other Deductions</span><span className="font-mono">- {inr(ded)}</span></div>}
            <div className="h-px bg-slate-100" />
            <div className="flex justify-between text-sm font-medium"><span className="text-slate-700">Taxable Income</span><span className="font-mono">{inr(taxable)}</span></div>
            <div className="flex justify-between text-sm"><span className="text-slate-500">Tax before Cess (after 87A rebate)</span><span className="font-mono">{inr(baseTax)}</span></div>
            <div className="flex justify-between text-sm"><span className="text-slate-500">Health &amp; Education Cess (4%)</span><span className="font-mono">{inr(cess)}</span></div>
            <div className="h-px bg-slate-100" />
            <div className="flex justify-between text-base font-semibold text-emerald-700"><span>Total Tax Payable</span><span className="font-mono">{inr(totalTax)}</span></div>
          </div>
          <p className="text-xs text-slate-400 mt-4">Based on FY 2025-26 slabs with Section 87A rebate (new regime: nil tax up to ₹12L taxable income; old regime: up to ₹5L). Marginal relief and surcharge not included — verify with a CA for high-income cases.</p>
        </div>
      </div>
    </div>
  );
}

/* ===================== TASKS & DUE DATES ===================== */

const STATUTORY_DUE_DATES = [
  { item: 'GSTR-1 (Monthly)', due: '11th of next month' },
  { item: 'GSTR-1 (QRMP, Quarterly)', due: '13th of month after quarter' },
  { item: 'GSTR-3B (Monthly)', due: '20th of next month' },
  { item: 'GSTR-3B (QRMP, Quarterly)', due: '22nd/24th of month after quarter (state-wise)' },
  { item: 'TDS Payment', due: '7th of next month (30th April for March)' },
  { item: 'TDS Return (24Q/26Q)', due: '31st of month after quarter' },
  { item: 'Advance Tax (Q1-Q4)', due: '15th Jun / Sep / Dec / Mar' },
  { item: 'ITR Filing (non-audit)', due: '31st July' },
  { item: 'ITR Filing (audit cases)', due: '31st October' },
  { item: 'Tax Audit Report (Form 3CD)', due: '30th September' },
];

function TasksDeadlines({ data, update }) {
  const [form, setForm] = useState({ title: '', clientId: '', dueDate: '' });

  const addTask = () => {
    if (!form.title.trim()) return;
    update({ tasks: [...data.tasks, { ...form, id: uid(), done: false }] });
    setForm({ title: '', clientId: '', dueDate: '' });
  };

  const toggleTask = (id) => {
    update({ tasks: data.tasks.map(t => t.id === id ? { ...t, done: !t.done } : t) });
  };

  const removeTask = (id) => {
    update({ tasks: data.tasks.filter(t => t.id !== id) });
  };

  const clientName = (id) => data.clients.find(c => c.id === id)?.name || '—';

  return (
    <div>
      <h2 className="text-xl font-bold text-slate-900 mb-1">Tasks &amp; Due Dates</h2>
      <p className="text-sm text-slate-500 mb-6">Track follow-ups and keep statutory due dates handy.</p>

      <div className="grid md:grid-cols-2 gap-4">
        <div className="space-y-4">
          <div className="bg-white border border-slate-200 rounded-xl p-5">
            <h3 className="font-semibold text-slate-900 text-sm mb-3">Add Task</h3>
            <div className="space-y-2">
              <input className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm" placeholder="Task title (e.g. File GSTR-3B for July)"
                value={form.title} onChange={e => setForm({ ...form, title: e.target.value })} />
              <select className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm" value={form.clientId} onChange={e => setForm({ ...form, clientId: e.target.value })}>
                <option value="">No client linked</option>
                {data.clients.map(c => <option key={c.id} value={c.id}>{c.name}</option>)}
              </select>
              <input type="date" className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm" value={form.dueDate} onChange={e => setForm({ ...form, dueDate: e.target.value })} />
              <button onClick={addTask} className="flex items-center gap-2 bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-medium px-4 py-2 rounded-lg">
                <Plus size={15} /> Add Task
              </button>
            </div>
          </div>

          <div className="bg-white border border-slate-200 rounded-xl p-5">
            <h3 className="font-semibold text-slate-900 text-sm mb-3">Task List</h3>
            {data.tasks.length === 0 && <p className="text-sm text-slate-400">No tasks yet.</p>}
            <ul className="space-y-2">
              {data.tasks.map(t => (
                <li key={t.id} className="flex items-center gap-3 text-sm border-b border-slate-100 pb-2 last:border-0 last:pb-0">
                  <button onClick={() => toggleTask(t.id)} className={t.done ? 'text-emerald-600' : 'text-slate-300'}>
                    {t.done ? <CheckCircle2 size={18} /> : <Circle size={18} />}
                  </button>
                  <div className="flex-1">
                    <div className={t.done ? 'line-through text-slate-400' : 'text-slate-700'}>{t.title}</div>
                    <div className="text-xs text-slate-400">{clientName(t.clientId)} {t.dueDate && '· ' + t.dueDate}</div>
                  </div>
                  <button onClick={() => removeTask(t.id)} className="text-slate-400 hover:text-red-500"><Trash2 size={15} /></button>
                </li>
              ))}
            </ul>
          </div>
        </div>

        <div className="bg-white border border-slate-200 rounded-xl p-5">
          <h3 className="font-semibold text-slate-900 text-sm mb-3">Statutory Due Date Reference</h3>
          <table className="w-full text-sm">
            <tbody>
              {STATUTORY_DUE_DATES.map(d => (
                <tr key={d.item} className="border-b border-slate-100 last:border-0">
                  <td className="py-2 text-slate-700">{d.item}</td>
                  <td className="py-2 text-right font-mono text-slate-500 text-xs">{d.due}</td>
                </tr>
              ))}
            </tbody>
          </table>
          <p className="text-xs text-slate-400 mt-3">Dates may shift due to government notifications/extensions — always confirm on the GST/Income Tax portal.</p>
        </div>
      </div>
    </div>
  );
}

/* ===================== TALLY EXPORT ===================== */

function TallyExport({ data, update }) {
  const [form, setForm] = useState({ date: '', party: '', type: 'Sales', amount: '', gstRate: '18' });

  const addEntry = () => {
    if (!form.party.trim() || !form.amount) return;
    update({ tallyEntries: [...data.tallyEntries, { ...form, id: uid() }] });
    setForm({ date: '', party: '', type: 'Sales', amount: '', gstRate: '18' });
  };

  const removeEntry = (id) => {
    update({ tallyEntries: data.tallyEntries.filter(e => e.id !== id) });
  };

  const downloadXml = () => {
    const vouchers = data.tallyEntries.map(e => {
      const amt = Number(e.amount) || 0;
      const rate = Number(e.gstRate) || 0;
      const taxable = amt / (1 + rate / 100);
      const tax = amt - taxable;
      const ledgerEntries = [
        `<ALLLEDGERENTRIES.LIST><LEDGERNAME>${e.party}</LEDGERNAME><ISDEEMEDPOSITIVE>${e.type === 'Sales' ? 'No' : 'Yes'}</ISDEEMEDPOSITIVE><AMOUNT>${e.type === 'Sales' ? amt : -amt}</AMOUNT></ALLLEDGERENTRIES.LIST>`,
        `<ALLLEDGERENTRIES.LIST><LEDGERNAME>${e.type === 'Sales' ? 'Sales Account' : 'Purchase Account'}</LEDGERNAME><ISDEEMEDPOSITIVE>${e.type === 'Sales' ? 'Yes' : 'No'}</ISDEEMEDPOSITIVE><AMOUNT>${e.type === 'Sales' ? -taxable : taxable}</AMOUNT></ALLLEDGERENTRIES.LIST>`,
        `<ALLLEDGERENTRIES.LIST><LEDGERNAME>GST @ ${rate}%</LEDGERNAME><ISDEEMEDPOSITIVE>${e.type === 'Sales' ? 'Yes' : 'No'}</ISDEEMEDPOSITIVE><AMOUNT>${e.type === 'Sales' ? -tax : tax}</AMOUNT></ALLLEDGERENTRIES.LIST>`,
      ].join('');
      return `<TALLYMESSAGE xmlns:UDF="TallyUDF"><VOUCHER VCHTYPE="${e.type}" ACTION="Create"><DATE>${(e.date || '').replace(/-/g, '')}</DATE><VOUCHERTYPENAME>${e.type}</VOUCHERTYPENAME><PARTYLEDGERNAME>${e.party}</PARTYLEDGERNAME>${ledgerEntries}</VOUCHER></TALLYMESSAGE>`;
    }).join('');

    const xml = `<ENVELOPE><HEADER><TALLYREQUEST>Import Data</TALLYREQUEST></HEADER><BODY><IMPORTDATA><REQUESTDESC><REPORTNAME>Vouchers</REPORTNAME></REQUESTDESC><REQUESTDATA>${vouchers}</REQUESTDATA></IMPORTDATA></BODY></ENVELOPE>`;

    const blob = new Blob([xml], { type: 'text/xml' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'tally-vouchers.xml';
    a.click();
    URL.revokeObjectURL(url);
  };

  return (
    <div>
      <h2 className="text-xl font-bold text-slate-900 mb-1">Tally Export</h2>
      <p className="text-sm text-slate-500 mb-6">Enter vouchers and export a Tally-importable XML file.</p>

      <div className="bg-white border border-slate-200 rounded-xl p-5 mb-6">
        <h3 className="font-semibold text-slate-900 text-sm mb-3">Add Voucher Entry</h3>
        <div className="grid md:grid-cols-5 gap-3">
          <input type="date" className="border border-slate-300 rounded-lg px-3 py-2 text-sm" value={form.date} onChange={e => setForm({ ...form, date: e.target.value })} />
          <input className="border border-slate-300 rounded-lg px-3 py-2 text-sm" placeholder="Party / Ledger Name" value={form.party} onChange={e => setForm({ ...form, party: e.target.value })} />
          <select className="border border-slate-300 rounded-lg px-3 py-2 text-sm" value={form.type} onChange={e => setForm({ ...form, type: e.target.value })}>
            <option>Sales</option>
            <option>Purchase</option>
          </select>
          <input type="number" className="border border-slate-300 rounded-lg px-3 py-2 text-sm font-mono" placeholder="Amount (incl. GST)" value={form.amount} onChange={e => setForm({ ...form, amount: e.target.value })} />
          <select className="border border-slate-300 rounded-lg px-3 py-2 text-sm" value={form.gstRate} onChange={e => setForm({ ...form, gstRate: e.target.value })}>
            <option value="0">0%</option>
            <option value="5">5%</option>
            <option value="12">12%</option>
            <option value="18">18%</option>
            <option value="28">28%</option>
          </select>
        </div>
        <button onClick={addEntry} className="mt-3 flex items-center gap-2 bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-medium px-4 py-2 rounded-lg">
          <Plus size={15} /> Add Entry
        </button>
      </div>

      <div className="bg-white border border-slate-200 rounded-xl overflow-hidden">
        <div className="overflow-x-auto">
          <table className="w-full text-sm">
            <thead>
              <tr className="text-left text-xs uppercase text-slate-500 bg-slate-50">
                <th className="px-3 py-2">Date</th>
                <th className="px-3 py-2">Party</th>
                <th className="px-3 py-2">Type</th>
                <th className="px-3 py-2">Amount</th>
                <th className="px-3 py-2">GST%</th>
                <th className="px-3 py-2"></th>
              </tr>
            </thead>
            <tbody>
              {data.tallyEntries.length === 0 && (
                <tr><td colSpan="6" className="px-3 py-6 text-center text-slate-400">No entries yet. Add a voucher above.</td></tr>
              )}
              {data.tallyEntries.map(e => (
                <tr key={e.id} className="border-t border-slate-100">
                  <td className="px-3 py-2 font-mono text-xs">{e.date || '—'}</td>
                  <td className="px-3 py-2">{e.party}</td>
                  <td className="px-3 py-2">{e.type}</td>
                  <td className="px-3 py-2 font-mono">{inr(e.amount)}</td>
                  <td className="px-3 py-2 font-mono">{e.gstRate}%</td>
                  <td className="px-3 py-2 text-right">
                    <button onClick={() => removeEntry(e.id)} className="text-slate-400 hover:text-red-500"><Trash2 size={15} /></button>
                  </td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
        {data.tallyEntries.length > 0 && (
          <div className="p-4 border-t border-slate-100">
            <button onClick={downloadXml} className="flex items-center gap-2 bg-slate-900 hover:bg-slate-800 text-white text-sm font-medium px-4 py-2 rounded-lg">
              <Download size={15} /> Download Tally XML
            </button>
          </div>
        )}
      </div>
    </div>
  );
}

/* ===================== GST FILING (BETA) ===================== */

const FILING_STEPS = [
  'Sales register reconciled',
  'Purchase register reconciled with GSTR-2B',
  'GSTR-1 data prepared',
  'GSTR-1 filed on portal',
  'GSTR-3B liability computed',
  'Payment challan generated',
  'GSTR-3B filed on portal',
];

function GstFiling({ data, update }) {
  const [clientId, setClientId] = useState('');
  const [period, setPeriod] = useState('');

  const key = clientId && period ? `${clientId}_${period}` : null;
  const checklist = (key && data.filingChecklists[key]) || {};

  const toggleStep = (step) => {
    if (!key) return;
    const current = data.filingChecklists[key] || {};
    update({
      filingChecklists: {
        ...data.filingChecklists,
        [key]: { ...current, [step]: !current[step] },
      },
    });
  };

  const doneCount = Object.values(checklist).filter(Boolean).length;

  return (
    <div>
      <h2 className="text-xl font-bold text-slate-900 mb-1">GST Filing Tracker</h2>
      <p className="text-sm text-slate-500 mb-2">Track each return's filing progress per client and period.</p>

      <div className="bg-amber-50 border border-amber-200 text-amber-800 rounded-lg px-4 py-3 text-sm flex gap-2 mb-6">
        <AlertCircle size={16} className="mt-0.5 shrink-0" />
        <span>This is a <b>progress tracker</b>, not an automated filing system. Actual GST return submission must be done on the GST portal (gst.gov.in) or via a licensed GSP/ASP API integration with proper credentials — that requires a separate backend setup and cannot be done securely from this front-end tool.</span>
      </div>

      <div className="grid md:grid-cols-3 gap-3 mb-4">
        <select className="border border-slate-300 rounded-lg px-3 py-2 text-sm" value={clientId} onChange={e => setClientId(e.target.value)}>
          <option value="">Select client</option>
          {data.clients.map(c => <option key={c.id} value={c.id}>{c.name}</option>)}
        </select>
        <input className="border border-slate-300 rounded-lg px-3 py-2 text-sm" placeholder="Period (e.g. Jul-2025)" value={period} onChange={e => setPeriod(e.target.value)} />
        <div className="flex items-center text-sm text-slate-500">
          {key && <span>{doneCount} / {FILING_STEPS.length} steps completed</span>}
        </div>
      </div>

      {!key ? (
        <div className="bg-white border border-slate-200 rounded-xl p-6 text-center text-sm text-slate-400">
          Select a client and enter a period to start tracking GST filing progress.
        </div>
      ) : (
        <div className="bg-white border border-slate-200 rounded-xl p-5">
          <ul className="space-y-2">
            {FILING_STEPS.map(step => (
              <li key={step} className="flex items-center gap-3 text-sm border-b border-slate-100 pb-2 last:border-0 last:pb-0">
                <button onClick={() => toggleStep(step)} className={checklist[step] ? 'text-emerald-600' : 'text-slate-300'}>
                  {checklist[step] ? <CheckCircle2 size={18} /> : <Circle size={18} />}
                </button>
                <span className={checklist[step] ? 'line-through text-slate-400' : 'text-slate-700'}>{step}</span>
              </li>
            ))}
          </ul>
        </div>
      )}
    </div>
  );
}

/* ===================== MAIN APP ===================== */

export default function App() {
  const [active, setActive] = useState('dashboard');
  const [data, setData] = useState(emptyData);
  const [loaded, setLoaded] = useState(false);
  const [mobileOpen, setMobileOpen] = useState(false);
  const [saveError, setSaveError] = useState(false);

  useEffect(() => {
    (async () => {
      try {
        const res = await window.storage.get(STORAGE_KEY, true);
        if (res && res.value) {
          const parsed = JSON.parse(res.value);
          setData({ ...emptyData, ...parsed });
        }
      } catch (e) {
        // no existing data — start fresh
      }
      setLoaded(true);
    })();
  }, []);

  const update = async (partial) => {
    const newData = { ...data, ...partial };
    setData(newData);
    try {
      const result = await window.storage.set(STORAGE_KEY, JSON.stringify(newData), true);
      if (!result) setSaveError(true);
    } catch (e) {
      setSaveError(true);
    }
  };

  if (!loaded) {
    return (
      <div className="min-h-screen flex items-center justify-center bg-slate-50 text-slate-400 text-sm">
        Loading workspace...
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-slate-50 flex flex-col md:flex-row font-sans">
      <Sidebar active={active} setActive={setActive} mobileOpen={mobileOpen} setMobileOpen={setMobileOpen} />
      <div className="flex-1 p-4 md:p-8 max-w-6xl">
        {saveError && (
          <div className="bg-red-50 text-red-700 text-xs rounded-lg px-3 py-2 mb-4">
            Could not save to shared storage — changes may not persist. Try again in a moment.
          </div>
        )}
        {active === 'dashboard' && <Dashboard data={data} setActive={setActive} />}
        {active === 'clients' && <Clients data={data} update={update} />}
        {active === 'gst' && <GstTools />}
        {active === 'tds' && <TdsCalculator />}
        {active === 'itax' && <IncomeTaxCalculator />}
        {active === 'tasks' && <TasksDeadlines data={data} update={update} />}
        {active === 'tally' && <TallyExport data={data} update={update} />}
        {active === 'filing' && <GstFiling data={data} update={update} />}
      </div>
    </div>
  );
}
