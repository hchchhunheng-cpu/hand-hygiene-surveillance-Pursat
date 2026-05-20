# hand-hygiene-surveillance-Pursat
// GitHub Deployment Ready Version
// Steps:
// 1. Create GitHub repository: pursat-hand-hygiene-app
// 2. Upload this React app
// 3. Enable GitHub Pages in repository settings
// 4. Share public URL with hospital staff
// 5. Optional: connect Firebase/Supabase for cloud database

export default function PursatHandHygieneApp() {
  const { useState, useEffect } = React;

  const fiveMoments = [
    "Before touching a patient",
    "Before clean/aseptic procedure",
    "After body fluid exposure risk",
    "After touching a patient",
    "After touching patient surroundings",
  ];

  const sixSteps = [
    "Palm to palm",
    "Right palm over left dorsum and vice versa",
    "Palm to palm fingers interlaced",
    "Backs of fingers to opposing palms",
    "Rotational rubbing of thumbs",
    "Rotational rubbing of clasped fingers",
  ];

  const [records, setRecords] = useState([]);

  const [form, setForm] = useState({
    observer: "",
    department: "",
    staffName: "",
    profession: "Nurse",
    method: "Alcohol-Based Hand Rub",
    duration: "20-30 seconds",
    fiveMoment: fiveMoments[0],
    sixStepResults: sixSteps.reduce((acc, step) => {
      acc[step] = false;
      return acc;
    }, {}),
    compliant: "Yes",
    remarks: "",
    date: new Date().toISOString().split("T")[0],
  });

  useEffect(() => {
    const saved = localStorage.getItem("hand_hygiene_records");
    if (saved) {
      setRecords(JSON.parse(saved));
    }
  }, []);

  useEffect(() => {
    localStorage.setItem("hand_hygiene_records", JSON.stringify(records));
  }, [records]);

  const handleSubmit = (e) => {
    e.preventDefault();

    const completedSteps = Object.values(form.sixStepResults).filter(Boolean).length;

    const newRecord = {
      ...form,
      id: Date.now(),
      completedSteps,
      timestamp: new Date().toLocaleString(),
    };

    setRecords([newRecord, ...records]);

    setForm({
      observer: "",
      department: "",
      staffName: "",
      profession: "Nurse",
      method: "Alcohol-Based Hand Rub",
      duration: "20-30 seconds",
      fiveMoment: fiveMoments[0],
      sixStepResults: sixSteps.reduce((acc, step) => {
        acc[step] = false;
        return acc;
      }, {}),
      compliant: "Yes",
      remarks: "",
      date: new Date().toISOString().split("T")[0],
    });
  };

  const exportCSV = () => {
    if (records.length === 0) return;

    const headers = [
      "Date",
      "Observer",
      "Department",
      "Staff Name",
      "Profession",
      "5 Moments",
      "Method",
      "Duration",
      "Completed Steps",
      "Compliance",
      "Remarks",
    ];

    const rows = records.map((r) => [
      r.date,
      r.observer,
      r.department,
      r.staffName,
      r.profession,
      r.fiveMoment,
      r.method,
      r.duration,
      r.completedSteps,
      r.compliant,
      r.remarks,
    ]);

    const csvContent = [headers, ...rows]
      .map((e) => e.join(","))
      .join("\n");

    const blob = new Blob([csvContent], { type: "text/csv;charset=utf-8;" });
    const link = document.createElement("a");
    const url = URL.createObjectURL(blob);
    link.setAttribute("href", url);
    link.setAttribute("download", "hand_hygiene_surveillance.csv");
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
  };

  const alcoholCount = records.filter(
    (r) => r.method === "Alcohol-Based Hand Rub"
  ).length;

  const soapCount = records.filter(
    (r) => r.method === "Soap and Water"
  ).length;

  const compliantCount = records.filter(
    (r) => r.compliant === "Yes"
  ).length;

  const complianceRate =
    records.length > 0
      ? ((compliantCount / records.length) * 100).toFixed(1)
      : 0;

  return (
    <div className="min-h-screen bg-gray-100 p-6">
      <div className="max-w-7xl mx-auto">
        <div className="bg-white rounded-3xl shadow-xl p-6 mb-6">
          <h1 className="text-3xl font-bold text-center mb-2">
            Pursat Provincial Referral Hospital
          </h1>
          <h2 className="text-xl text-center text-gray-600 mb-4">
            Hand Hygiene Surveillance System
          </h2>
          <p className="text-center text-gray-500">
            Monitoring WHO 5 Moments and 6 Steps for Hand Hygiene
          </p>
        </div>

        <div className="grid grid-cols-1 md:grid-cols-4 gap-4 mb-6">
          <div className="bg-white rounded-2xl shadow p-4">
            <h3 className="font-semibold">Total Observations</h3>
            <p className="text-3xl font-bold">{records.length}</p>
          </div>

          <div className="bg-white rounded-2xl shadow p-4">
            <h3 className="font-semibold">Alcohol-Based Rub</h3>
            <p className="text-3xl font-bold">{alcoholCount}</p>
          </div>

          <div className="bg-white rounded-2xl shadow p-4">
            <h3 className="font-semibold">Soap & Water</h3>
            <p className="text-3xl font-bold">{soapCount}</p>
          </div>

          <div className="bg-white rounded-2xl shadow p-4">
            <h3 className="font-semibold">Compliance Rate</h3>
            <p className="text-3xl font-bold">{complianceRate}%</p>
          </div>
        </div>

        <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <div className="bg-white rounded-3xl shadow-xl p-6">
            <h3 className="text-2xl font-bold mb-4">
              Observation Form
            </h3>

            <form onSubmit={handleSubmit} className="space-y-4">
              <div>
                <label className="block font-medium mb-1">Date</label>
                <input
                  type="date"
                  className="w-full border rounded-xl p-2"
                  value={form.date}
                  onChange={(e) =>
                    setForm({ ...form, date: e.target.value })
                  }
                />
              </div>

              <div>
                <label className="block font-medium mb-1">Observer</label>
                <input
                  type="text"
                  className="w-full border rounded-xl p-2"
                  value={form.observer}
                  onChange={(e) =>
                    setForm({ ...form, observer: e.target.value })
                  }
                  required
                />
              </div>

              <div>
                <label className="block font-medium mb-1">Department</label>
                <input
                  type="text"
                  className="w-full border rounded-xl p-2"
                  value={form.department}
                  onChange={(e) =>
                    setForm({ ...form, department: e.target.value })
                  }
                  placeholder="ICU, Surgery, OPD..."
                  required
                />
              </div>

              <div>
                <label className="block font-medium mb-1">Staff Name</label>
                <input
                  type="text"
                  className="w-full border rounded-xl p-2"
                  value={form.staffName}
                  onChange={(e) =>
                    setForm({ ...form, staffName: e.target.value })
                  }
                />
              </div>

              <div>
                <label className="block font-medium mb-1">Profession</label>
                <select
                  className="w-full border rounded-xl p-2"
                  value={form.profession}
                  onChange={(e) =>
                    setForm({ ...form, profession: e.target.value })
                  }
                >
                  <option>Nurse</option>
                  <option>Doctor</option>
                  <option>Cleaner</option>
                  <option>Laboratory Staff</option>
                  <option>Other</option>
                </select>
              </div>

              <div>
                <label className="block font-medium mb-1">WHO 5 Moments</label>
                <select
                  className="w-full border rounded-xl p-2"
                  value={form.fiveMoment}
                  onChange={(e) =>
                    setForm({ ...form, fiveMoment: e.target.value })
                  }
                >
                  {fiveMoments.map((moment) => (
                    <option key={moment}>{moment}</option>
                  ))}
                </select>
              </div>

              <div>
                <label className="block font-medium mb-1">Method</label>
                <select
                  className="w-full border rounded-xl p-2"
                  value={form.method}
                  onChange={(e) => {
                    const method = e.target.value;
                    setForm({
                      ...form,
                      method,
                      duration:
                        method === "Alcohol-Based Hand Rub"
                          ? "20-30 seconds"
                          : "40-60 seconds",
                    });
                  }}
                >
                  <option>Alcohol-Based Hand Rub</option>
                  <option>Soap and Water</option>
                </select>
              </div>

              <div>
                <label className="block font-medium mb-1">Duration</label>
                <input
                  type="text"
                  className="w-full border rounded-xl p-2 bg-gray-100"
                  value={form.duration}
                  readOnly
                />
              </div>

              <div>
                <label className="block font-medium mb-2">WHO 6 Steps Completed</label>
                <div className="space-y-2">
                  {sixSteps.map((step) => (
                    <label key={step} className="flex items-center gap-2">
                      <input
                        type="checkbox"
                        checked={form.sixStepResults[step]}
                        onChange={(e) =>
                          setForm({
                            ...form,
                            sixStepResults: {
                              ...form.sixStepResults,
                              [step]: e.target.checked,
                            },
                          })
                        }
                      />
                      <span>{step}</span>
                    </label>
                  ))}
                </div>
              </div>

              <div>
                <label className="block font-medium mb-1">Compliance</label>
                <select
                  className="w-full border rounded-xl p-2"
                  value={form.compliant}
                  onChange={(e) =>
                    setForm({ ...form, compliant: e.target.value })
                  }
                >
                  <option>Yes</option>
                  <option>No</option>
                </select>
              </div>

              <div>
                <label className="block font-medium mb-1">Remarks</label>
                <textarea
                  className="w-full border rounded-xl p-2"
                  value={form.remarks}
                  onChange={(e) =>
                    setForm({ ...form, remarks: e.target.value })
                  }
                />
              </div>

              <button
                type="submit"
                className="w-full bg-blue-600 text-white rounded-2xl py-3 font-semibold hover:bg-blue-700"
              >
                Submit Observation
              </button>
            </form>
          </div>

          <div className="bg-white rounded-3xl shadow-xl p-6 overflow-auto">
            <div className="flex justify-between items-center mb-4">
              <h3 className="text-2xl font-bold">Observation Records</h3>
              <button
                onClick={exportCSV}
                className="bg-green-600 text-white px-4 py-2 rounded-xl hover:bg-green-700"
              >
                Export Excel/CSV
              </button>
            </div>

            <table className="w-full text-sm border-collapse">
              <thead>
                <tr className="bg-gray-200">
                  <th className="border p-2">Date</th>
                  <th className="border p-2">Department</th>
                  <th className="border p-2">5 Moments</th>
                  <th className="border p-2">Method</th>
                  <th className="border p-2">6 Steps</th>
                  <th className="border p-2">Compliance</th>
                </tr>
              </thead>
              <tbody>
                {records.map((r) => (
                  <tr key={r.id}>
                    <td className="border p-2">{r.date}</td>
                    <td className="border p-2">{r.department}</td>
                    <td className="border p-2">{r.fiveMoment}</td>
                    <td className="border p-2">{r.method}</td>
                    <td className="border p-2 text-center">
                      {r.completedSteps}/6
                    </td>
                    <td className="border p-2">{r.compliant}</td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
        </div>

        <div className="bg-white rounded-3xl shadow-xl p-6 mt-6">
          <h3 className="text-2xl font-bold mb-4">Sharing Link</h3>
          <p className="mb-2 text-gray-600">
            After deploying this app to Vercel, Netlify, or Firebase Hosting,
            deploy the project to GitHub Pages so everyone in the hospital can submit observations online.
          </p>

          <div className="bg-gray-100 rounded-xl p-3 text-sm break-all">
            https://your-github-username.github.io/pursat-hand-hygiene-app
          </div>
        </div>
      </div>
    </div>
  );
}
