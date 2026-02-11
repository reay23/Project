import React, { useState, useEffect } from "react";
import './App.css';

function App(){
  const [task, setTask] = useState('');
  const [tasks, setTasks] = useState([]);

  useEffect(() =>{
    const storedTasks = JSON.parse(localStorage.getItem('tasks'));
    if (storedTasks) setTasks(storedTasks);
  }, []);

  useEffect(() =>{
    localStorage.setItem('tasks', JSON.stringify(tasks));
  }, [tasks]);

  const addTask = () =>{
    if (task.trim() === '') return;
    const newTask = { id: Date.now(), text: task, completed: false };
    setTasks([...tasks, newTask]);
    setTask('');
  };

  const toggleComplete = (id) => {
    setTasks(tasks.map(t =>
      t.id === id ? {...t, completed: !t.completed } : t
    ));
  };

  const deleteTask = (id) => {
    setTasks(tasks.filter(t => t.id !== id));
  };

  return( 
  <div className="Project">
    <h1>React TaskMate</h1>
    <div className="Input-sector">
      <input
      type="text"
      value={task}
      onChange={(e) => setTask(e.target.value)}
      placeholder="Enter a task"
      />
      <button onClick={addTask}>Add</button>
    </div>
    <ul className="rask-list">
      {tasks.map((t) => {
        <li key={t.id} className={t.completed ? 'completed' : ''}>
          <span onClick={() => toggleComplete(t.id)}>{t.text}</span>
          <button onClick={() => deleteTask(t.id)}>X</button>
        </li>
      })}
    </ul>
  </div>
  );
}

export default App
